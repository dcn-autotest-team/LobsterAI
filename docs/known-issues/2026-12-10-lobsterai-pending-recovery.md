# LobsterAI 会话被 pending recovery 永久锁死 —— 遗留问题与交接（2026-12-10）

> 状态：现场已止血，代码层未修。留给接手 agent 的是 T1（上游/补丁级修复）与 T2（预防性改造），T3/T4 只是收尾动作。
> 本机（Windows，桌面端 2026.12.9）实测，非推测；证据路径见文末。

## 0. 一句话结论

选「智能分流」（模型分组 `group/smart-split`）时，一轮运行结束后**终态事件到达不了桌面端**，`remote_state` 的 `run:<会话id>` 永久停在 `reconciling`；提交闸门 `run.status === 'reconciling'` 一律拒绝新消息，且**没有超时兜底**，重启桌面端也无效。
规避手段只有两个：会话/agent 换具体模型（已做），或手工把卡住的 run 改成终态（已做）。

## 1. 复现

1. 把会话或 agent 的模型设为分组模型（本机为 `custom_3/group/smart-split`，「智能分流」）。
2. 发第一轮消息：正常出回复（但这一轮结束时已经留下隐患）。
3. 再发第二轮：立刻报「发送消息失败：这次任务的执行或模型设置尚未确认，请稍后重试或新建任务继续……」。
4. 重启客户端后重发：仍然失败。`userData/logs/main-*.log` 每次都有：

```
[SessionCommand] Blocked by pending recovery {
  sessionId: '<sid>', action: 'submit', hasInputFence: false,
  fenceBootId: null, fencePhase: null, hasSyncTarget: false,
  runStatus: 'reconciling', gatewayBootId: 'dsh-v1'
}
```

`userData/logs/remote.log` 同期只有 `desktop.run.outcome_unknown`，几乎没有 `desktop.run.terminal`。

## 2. 代码级定位（本 fork `main`，对应上游 netease-youdao/LobsterAI）

| 位置 | 作用 | 问题 |
| --- | --- | --- |
| `src/main/remote/sessionCommandService.ts:83-119` | `observeRun()` 接收运行时状态并落库 | 92-97 行：`gatewayRun:<sid>` 映射的 `runId/remoteRunId` 不严格匹配就 `return`，**终态事件被静默丢弃**；`gatewayBootId === DSH_REMOTE_BINDING_VERSION` 时还会丢弃「上一轮的迟到终态」 |
| `src/main/remote/sessionCommandService.ts:266` | `reconcileSession()` 用恢复快照结算 run | 条件是 `run?.status === 'reconciling' && gatewayRunId && snapshot.runId === gatewayRunId`；**没有 `gatewayRun:<sid>` 绑定时永远不会进这个分支**，快照永远 `unknown` |
| `src/main/remote/sessionCommandService.ts:283-290` | 结算判定与 `Recovery snapshot remained unsettled` 日志 | 未结算只记日志，不降级、不超时 |
| `src/main/remote/sessionCommandService.ts:383-386` | 提交闸门 | `inputFence` 存在或 `run.status === 'reconciling'` → 抛 `remoteSessionRecoveryRequired`，无豁免、无时间维度 |
| `src/main/remote/remoteStore.ts:436-443` | 启动时 `recoverRunRows()` | 非终态的 run **一律改回 `reconciling`**（443 行），这是「重启无效」的直接原因 |
| `src/renderer/components/cowork/CoworkView.tsx:653` | 新建会话打日志 `creating session with model X; agent model is Y` | 新会话默认模型来自 **agent 的 `model` 字段**，不是界面缓存；agent 是分组模型时必然复发 |
| `src/renderer/components/cowork/agentModelSelection.ts:45,57,103` | `resolveEffectiveModel` / `resolveAgentModelSelection` / `useAgentSelectedModel` | 模型解析入口，T2 的改造点候选 |

终态集合定义（`succeeded/failed/cancelled/interrupted`）：`src/main/remote/remoteAvailabilitySource.ts:12`、`remoteFileSync.ts:65`、`remoteLocalGc.ts:25` 等多处各自定义；`agentSettingsConversation/runtime.ts:22` 另有一份把 `reconciling` 也算终态的写法，容易混。

## 3. 待办（按可分配性）

### T1 代码修复：给 `reconciling` 加收敛路径（高）

两条互补路径，任一都能止血，建议都做：

1. **提交闸门复用「可证明非活跃」判定**：`gatewayRun:<sid>` 绑定缺失（等同 upstream issue #3346 里的 `MissingGatewayBinding`）、`cowork_sessions.status` 非 running、运行时 `isSessionActive()` 为 false 时，直接结算为 `interrupted` 而不是拦截。改造点：`sessionCommandService.ts:266` 与 `:383`。
2. **加超时兜底**：`run:` 的 `startedAt` 超过阈值（建议与「dsh 最后 `turn/end` 早于 startedAt」联合判断，阈值 10~15 分钟）且无 `gatewayRun` 绑定 → 结算 `failed`/`interrupted`，并写 `finishedAt` + `statusVersion+1`。

验收：

- 新增单测：构造「只有 `run:`、无 `gatewayRun:`、`runHistory` 同为 reconciling」的会话，断言闸门放行且 run 被结算为终态（现有用例参考 `src/main/remote/remoteLegacyRecovery.test.ts`、`sessionCommandService.*.test.ts`）。
- `npm test`（vitest）相关文件全绿；不得改动其它 lane 的测试基线。
- 手工回归：分组模型会话连发两轮成功，`remote.log` 每轮都出现 `desktop.run.terminal`。

> 手上已有上游 issue **#3358**（run 卡 reconciling 且无超时兜底，OPEN）与 **#3306/#3307**（插件注入上下文行导致的回合归属失败）。本条的增量信息是：**触发源是分组模型分派**（不是只跟插件有关），以及**新会话默认模型取 agent 的 model 字段**（所以不改 agent 就会不断新建卡死会话）。是否同步到 #3358 待用户拍板，未提交。

### T2 预防：分组模型不参与新会话默认值（中）

当 agent（`agents.model`）或会话（`cowork_sessions.model_override`）是分组模型（id 形如 `*/group/*`）时，创建会话/定时任务会话回落为具体模型（本机口径：`lobsterai-server/deepseek-flash`），或在 UI 里强制要求选择具体模型。

改造点：`CoworkView.tsx:653` 之前的 `currentAgentSelectedModelRef` 解析链（`agentModelSelection.ts`），以及定时任务 `session_target='isolated'` 的建会话路径（`lobsterai_scheduled_tasks` → 新建隔离会话）。

验收：日志里新建会话不再出现 `agent model is <...>/group/...`；`lobster_scheduled_task_runs` 跑完不留 `reconciling`。

### T3 收尾：`乐乐` agent 的模型（低，界面操作，非代码）

`agents` 表里 `a5f6ef95-be93-4fa3-a1b4-fc2d2b312a05`（乐乐）仍是 `custom_3/group/smart-split`。它的 `agent_ownership.owner_kind='owned'`，触发器 `agent_owned_update_guard` 会拒绝脚本直改（`agent_write_context.trusted != 1` 时 RAISE ABORT）。

**只能在应用内「Agent 设置」改**；不要为省事去写 `agent_write_context.trusted=1` 绕过保护。

### T4 验证（必须，1 次真实发送）

改完需要一次真实动作才能证明修好：

1. 新建会话，看 `main-*.log` 是否出现 `creating session with model lobsterai-server/deepseek-flash; agent model is lobsterai-server/deepseek-flash`。
2. 同一会话连发两轮，第二轮正常出回复。
3. `remote_state` 里 `run:%` 无 `reconciling`；`remote.log` 出现 `desktop.run.terminal`。

今日只做到「库层修复 + 重启」，**尚未做这条真实发送验证**。

### T5 观察：会话级模型改动要重启才生效（低）

`cowork_sessions.model_override` 改完后，渲染进程仍用启动时读入的内存值，必须重启桌面端一次才重读（本机已验证：改库后不重启无效，重启后生效且未被回写）。属同一缺陷家族的体验问题，可并入 T1 一并上报。

## 4. 本机已做处置（供对照，不要回滚）

| 时间 | 动作 | 证据 |
| --- | --- | --- |
| 16:14 | 清 1 条卡死 run（会话 `8a659880-…`「审计并精简仓库文本为可执行代码」，08:12Z 那轮），会话状态 `completed` → run 标 `succeeded` 并补 `finishedAt`，`statusVersion+1` | `fix_stuck_runs.py --apply` 输出；复查 `reconciling` 记录 0 条 |
| 16:16 | 5 个仍用分组的会话 → `lobsterai-server/deepseek-flash` | 复查剩余分组会话 0 |
| 16:18 | 主 agent（`agents.id='main'`，`owner_kind='default'`，不受触发器拦）model → 同值 | 复查库值；重启后未被回写 |
| 16:19 | 连续重启桌面端两次让渲染进程重读 agent 模型 | `main-2026-12-10.log` 两次 startup |

改前全量备份（SQLite backup API，非文件复制）：

- `D:\agent\lobsterai-fix\backup\lobsterai-20261210-161415.sqlite`（清 run 前）
- `D:\agent\lobsterai-fix\backup\lobsterai-20261210-161647.sqlite`（改模型前）

## 5. 现成工具

| 脚本 | 用途 |
| --- | --- |
| `D:\agent\lobsterai-fix\fix_stuck_runs.py` | 默认诊断；`--apply` 自动备份后把 `reconciling` 的 `run:`/`runHistory:` 改终态；`--session <id>` 只修一个 |
| `D:\agent\lobsterai-fix\fix_session_models.py` | 把会话级分组模型改成具体模型（`--apply` 生效） |
| `D:\agent\lobsterai-fix\fix_agent_model.py` | 含 `agents` 批量改，**遇 owned agent 会整体中止**，批量场景别直接用 |
| `D:\agent\lobsterai-fix\一键修复-LobsterAI发送消息失败.cmd` | 一键清卡死 |

诊断口径：

- 卡死判定：`select count(*) from remote_state where key like 'run:%' and value like '%reconciling%'`
- 新会话是否走分组：`grep "creating session with model" userData/logs/main-*.log`
- 可用模型清单（只读）：`GET https://lobsterai-server.youdao.com/api/models/available`，需要 `kv.auth_tokens` 里的 accessToken；官方模型 id 形如 `lobsterai-server/deepseek-flash`

## 6. 禁区

- 不写 `agent_write_context.trusted=1` 绕过 owned agent 的保护触发器。
- 不直接 `DELETE` `remote_state` 的 run 记录（保留终态，便于追账）；改前必须 backup。
- 退出/升级桌面端前先确认没有在跑的 run（有则在跑任务会再制造一条 reconciling）。
- 不要在别的 agent 正在改的 `cowork_sessions` 上重复写同一会话的 `model_override`。

## 7. 关联

- 上游 issue：**#3358**（run 卡 reconciling 无超时兜底，2026.12.9 / dsh 运行时，OPEN）、**#3306/#3307**（插件注入上下文行 → 回合归属失败）、#3346（legacy reconciling 分类）。
- 本机记忆条目：`viking://user/default/memories/entities/tools/lobsterai.md`（含 2026-12-06 与 2026-12-10 两轮排查的完整日志原文、备份路径与脚本清单）。

## 8. 更正（2026-12-10 18:30）：终态丢失与模型无关

当天晚些时候的本机实测推翻了 12-06 的「只有分组模型才丢终态」：

| 会话 | 会话模型 | dispatch_started | terminal | outcome_unknown |
| --- | --- | --- | --- | --- |
| 8a659880 | `lobsterai-server/deepseek-flash` | 2 | 0 | 2 |
| b461044f | `custom_3/npu/deepseek-v41-flash-1017-w4a8` | 1 | 0 | 1 |
| 2da430b9 | 空（继承 agent/默认） | 1 | 0 | 1 |
| 52b0b828 | `lobsterai-server/deepseek-flash` | 1 | 0 | 1 |

合计 `dispatch_started` 5 次、`terminal` **0** 次。换了具体模型、甚至走 agent 默认，终态一样不到达。因此：

- **T1 是全量问题**，不是某个模型分派分支的边角；优先级应提到最高（每条会话第二轮必被拦）。
- **T2/T3 只是消除「分组分派额外的问题」**，不能解决主问题；前文以模型相关性作推断的那部分结论作废。

### 本机临时缓解（不是修复）

`D:\agent\lobsterai-fix\watch_stuck_runs.py`：常驻轮询（3s），结算条件为「run 非终态 + `cowork_sessions.status` 非 running + run 年龄 ≥ 4s + 最后一条消息静默 ≥ 2s + 无 `inputFence`」，结算时补 `finishedAt`、`statusVersion+1`，每次结算写 `watch_settled.jsonl` 便于回溯。开机自启用 Startup 目录下的 VBS（无窗口）。

代价与边界：每轮结束后约 4~6 秒窗口内仍可能被拦（需等几秒再发）；进程被杀后失效；服务器侧一旦修好应立即停用，避免与官方收敛逻辑争抢。**真正的修复仍应落在 `observeRun` 的终态匹配与 `reconcileSession` 的收敛（T1）。**

---

整理人：zcode（运维口径，2026-12-10 16:30 左右，基于本机实测）
