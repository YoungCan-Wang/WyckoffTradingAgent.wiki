# (十一) Conversation Turn 会话状态机

会话层在 `cli/conversation/`，由 TUI（终端图形界面）驱动。它解决的不是「模型怎么调工具」，而是：**一次用户提交在会话里处于什么阶段、短「继续」该重试原问题还是续 workflow、取消/失败后还能不能接上上下文**。

术语定义见主仓库
[GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md)
第 14 节；模块入口与队列现状见
[docs/ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md)。
本页只解释设计边界与取舍。

`AgentRuntime`（智能体运行时）负责模型↔工具闭环，见[(一) 运行时 Loop](11_01_Agent_Runtime)。本页是 Runtime **之上** 的会话控制器：TUI 渲染与按键，Session 拥有 `ActiveTurn`（当前轮次）、`input_queue`（下一轮排队）和 `steering_queue`（本轮转向）。

```mermaid
flowchart LR
    U["用户输入 / Ctrl+C"] --> TUI["TUI 渲染"]
    TUI --> S["ConversationSession"]
    S -->|Submit / ResumeTurn| R["AgentRuntime.run_stream"]
    R -->|done / turn_cancelled / turn_failed| S
    S --> TUI
```

---

### 11.1 为什么需要独立状态机

此前状态散落在 TUI 的 `_busy`、取消事件、消息回滚，以及 workflow 的短「继续」启发式里。典型故障是：模型报 `ResourceExhausted`（资源耗尽）后用户切模型再输入「继续」，却被展开成 `继续 workflow … status: failed`，原问题丢失。

根因不是缺一个字符串分支，而是会话层没有一等公民的 Turn（对话轮次）生命周期。字符串启发式互相抢优先级，无法表达 Failed / Cancelled handle（可恢复句柄）。

设计取舍：

- **不重写** `AgentRuntime` 主循环；只补 TurnOutcome（轮次终态）事件契约。
- **FallbackProvider**（故障切换模型适配层）与用户主动 ResumeTurn（继续本轮）分层，不合并成一个概念。
- Loop Guard（循环守卫）是「模型漏调工具」的纠偏状态机，见[(五) Loop Guard](11_05_Loop_Guard)；与本页的会话 Turn 状态机无关。

---

### 11.2 TurnPhase（轮次阶段）

`ConversationSession`（会话控制器）持有至多一个 `ActiveTurn`。忙闲不再靠布尔 `_busy`，而由 phase（阶段）是否落在 running phases（运行中阶段集合）决定。

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Idle
  Idle --> Submitted: SubmitUserText
  Submitted --> Running: WorkerStart
  Running --> Streaming: model_start_or_delta
  Streaming --> ToolRunning: tool_calls
  ToolRunning --> Streaming: tools_done_more_rounds
  Streaming --> AwaitingUser: ask_user_or_approval
  AwaitingUser --> Running: UserAnswer
  Streaming --> Completed: done
  ToolRunning --> Completed: done
  Running --> Cancelling: CancelRequested
  Streaming --> Cancelling: CancelRequested
  ToolRunning --> Cancelling: CancelRequested
  Cancelling --> Cancelled: turn_cancelled
  Running --> Failed: turn_failed
  Streaming --> Failed: turn_failed
  ToolRunning --> Failed: turn_failed
  Failed --> Submitted: ResumeTurn
  Cancelled --> Submitted: ResumeTurn
  Failed --> Idle: AbandonOrNewQuestion
  Cancelled --> Idle: AbandonOrNewQuestion
  Completed --> Idle: TurnClosed
```

| Phase（阶段） | 含义 |
|---|---|
| `idle` | 无活跃 turn |
| `submitted` / `running` | 已提交，worker（工作线程）启动前后 |
| `streaming` / `tool_running` | 模型流式输出 / 工具执行中 |
| `awaiting_user` | 等待用户答问或审批 |
| `cancelling` → `cancelled` | 用户中断，保留可 Resume 句柄 |
| `failed` | 异常结束，保留可 Resume 句柄 |
| `completed` | 成功结束并清空 ActiveTurn |

状态栏由 phase 驱动（如 `turn:streaming`、`turn:failed`），并可显示 `queued:N` / `steer:N`。

---

### 11.3 「继续」意图仲裁（唯一入口）

所有聊天文本（非斜杠命令）经 `resolve_user_intent()`（用户意图解析）仲裁，优先级固定：

1. **答问**：`awaiting_user` 或存在 pending user question（待回答提问）。
2. **Pending workflow 审批**：批准 / 拒绝 / 修订；短「继续」可以等于 approve（批准）。
3. **ResumeTurn**：当前 turn 为 `failed` / `cancelled`，输入是短继续短语，且**不含**显式 `workflow` / `工作流` / `wf_*` → 重试**原问题**。
4. **ResumeWorkflow**：短继续且存在可续 workflow → 展开为 workflow 续跑提示。
5. **SteerTurn**：turn 仍在运行中，且输入是 `!指令` 或 `/steer …` → 入 `steering_queue`（**本轮**下一跳生效，不杀 turn）。
6. **EnqueueInput**：turn 仍在运行中的普通文本 → 入 `input_queue`（**下一轮**再发）。
7. **SubmitNewTurn**：新问题；同时放弃旧 Failed / Cancelled handle。

短继续短语的判定复用 `is_recent_workflow_followup()`（是否像「接着刚才那个」），但只作辅助函数，不再作为 TUI 旁路直接改写用户输入。

忙时三种输入语义（安卓对标）：

| 意图 | 行为 | 对标 |
|---|---|---|
| **queue**（默认） | 等当前 Job 结束再启下一个 | WorkManager 排队 |
| **steer**（`!` / `/steer`） | 改正在跑的 Job 参数（注入 messages） | 更新进行中 Work 的输入 |
| **cancel**（Ctrl+C） | 协作取消 + checkpoint；可「继续」 | `CancellationSignal` |

状态栏可显示 `queued:N` 与 `steer:N`。turn 完成 / 取消 / 失败 / abandon 时清空 `steering_queue`，避免残留指令串到无关新问题。

---

### 11.4 Resume（继续）分层

| 层 | 行为 | 不是什么 |
|---|---|---|
| **ResumeTurn** | 新开 Submitted，重放原 `user_text`（用户原文）；模型侧可带 soft context | 不是续最近 workflow |
| **Soft checkpoint（软检查点）** | 注入 `<turn-resume-context>`：原问题、已完成工具摘要、失败原因 | 不是断点续跑 |
| **Hard mid-tool resume（硬断点续跑）** | 持久化 messages 切片与 `completed_tool_call_ids`；`run_stream(resume_from=...)` 跳过已完成 tool_call（工具调用） | 写操作不可盲目 skip，需重新确认策略 |
| **FallbackProvider** | Provider 层自动切换备用模型 | 不是用户说的「继续」 |

ResumeTurn 时：消息内容可以是 soft prompt（软续跑提示），但 `ActiveTurn.user_text` 必须仍是原始用户问题，避免第二次「继续」把整段 resume context（续跑上下文）当成原句。

系统通知 turn（`[SYSTEM NOTIFICATION]`）失败后**不**进入 ResumeTurn，见[(六) 后台长任务](11_06_Background_Tasks)。

---

### 11.5 与 Runtime 的终态契约

Session 只认明确终态，不再靠「generator（生成器）静默结束」推断失败：

| RuntimeEvent（运行时事件） | Session 行为 |
|---|---|
| `done` | `completed`，清空 ActiveTurn |
| `turn_cancelled` | `cancelled`，保留句柄与可选 checkpoint（检查点） |
| `turn_failed` | `failed`，记录 `failure.kind`（失败类别：限流 / 网络 / 鉴权等），再允许上层 re-raise（重新抛出） |

工具批次间隙轮询 `cancel_check`（取消检查），使 Ctrl+C 不必干等上游流式读超时。

取消时序要点：

- Ctrl+C：立即进入 `cancelling` 并停 spinner（加载动画）。
- `cancel_event`（取消事件）在新 turn 的 `begin_turn` 时清理；worker 启动时**不得**清掉已置位的取消，否则会丢掉 Submitted 阶段的中断。
- Runtime 在发出 `turn_cancelled` 前会为未应答的 `tool_call` 补齐 aborted toolResult（见[(一)](11_01_Agent_Runtime)），保证对话历史可 hard resume。

Scratchpad（运行追踪文件）中断检测改为显式 banner（横幅提示）：恢复会话历史后提示用户输入「继续」，不再静默自动重发，见[(八) Scratchpad](11_08_Scratchpad)。

---

### 11.6 边界与未对齐项

- **CLI / TUI 专属**：Web 读盘室没有同构的 `ConversationSession` / SteerTurn；它用 message queue + 软「继续本轮」+ AI SDK 审批。见[(九) 多端应用适配](11_09_Platform_Channels)。
- **不替代** pending workflow 审批、`build_resume_prompt`（workflow 续跑提示构造）或 Loop Guard 的 `_internal_retry`（内部纠偏重试）。
- **Hard resume** 跳过已完成只读工具；写操作（持仓更新、写文件、执行命令等）必须重新确认，不可因 checkpoint 存在就静默 skip（跳过）。
- **Workflow 路径**暂不注入 `steer_drain`；转向目前主要服务 direct `AgentRuntime`。

---

返回 [系列索引](11_Tech_Agent_Design)
