# (一) 运行时 Loop 与 Provider 抽象

运行时分派在 `cli/workflows/dispatch.py::build_turn_runtime()`：普通对话进入 `cli/runtime.py::AgentRuntime`，多阶段任务进入 `cli/workflows/executor.py::WorkflowExecutor`。本页先讲 direct Agent loop，再说明两者的边界。

它把一次用户请求拆成一个 provider-agnostic（不绑定具体模型供应商）的事件循环。这里保留两张图：

- **简版图**：用于快速理解 Agent Runtime（智能体运行时）的主循环，适合作为本节的入口视图。
- **详版图**：用于展开工程细节，说明记忆、压缩、工具审批、后台任务、大结果落盘、错误回灌和循环保护。

### 简版：核心闭环

```mermaid
flowchart TD
    U["用户消息"] --> W{"运行时分派"}
    W -->|普通对话| M["TUI 召回记忆并临时注入"]
    W -->|多阶段任务| WF["WorkflowExecutor<br/>phases / tasks"]
    M --> C["AgentRuntime<br/>上下文检查与压缩"]
    C --> L["provider.chat_stream"]
    L --> K["消费 chunk 流式片段"]
    K -->|text_delta| T["流式渲染"]
    K -->|thinking_delta| R["推理内容记录"]
    K -->|tool_calls| A["追加 assistant tool message"]
    A --> Prep["prepareToolCall<br/>存在 / schema+Convert / scope"]
    Prep -->|reject| O0["tool_error 结构化回灌"]
    Prep -->|accept| B["按工具并发安全性分批"]
    B --> E["执行工具（结果按 call 序写回）"]
    E --> O["tool observation 回灌 messages"]
    O0 --> O
    O --> C
    K -->|finish length / 轮次触顶| AC["decide_agent_loop<br/>自动续跑 ≤2"]
    AC --> C
    K -->|无工具调用| G["Loop Guard 循环守卫检查必需工具"]
    G -->|漏调| P["注入 retry user message"]
    P --> C
    G -->|完成| Steer{"steering_queue 非空?"}
    Steer -->|是| C
    Steer -->|否| D["done event / 保存日志"]
```

简版图只表达一件事：**Agent 不是一次模型问答，而是“模型推理 → 工具执行 → 观察结果回灌 → 再次推理”的闭环**。先看这张图可以快速建立整体理解，再继续阅读后面的工程细节。

### 详版：工程展开

详版图沿着三条线展开：

1. **调用前处理**：TUI 在进入 runtime 前召回并临时注入记忆；`AgentRuntime` 识别必需工具并在必要时压缩上下文。
2. **工具执行治理**：最大轮数、并发/串行分批、高风险审批、后台任务、死循环检测。
3. **模型后处理**：工具结果或错误回灌、大结果落盘、漏调必需工具时纠偏、最终保存日志。

```mermaid
flowchart TD
    U["用户消息"] --> M["TUI build_memory_context<br/>召回相关记忆"]
    M --> I["TUI 瞬态注入<br/>relevant-memories"]
    I --> X["AgentRuntime resolve_turn_expectation<br/>识别本轮必需工具"]
    X --> C{"估算 token（令牌）是否超过<br/>压缩阈值"}
    C -->|是| C0["flush_memory_before_compaction<br/>压缩前提取持久偏好"]
    C0 --> C1["复制 head 并运行<br/>shrink_stale_tool_results"]
    C1 --> C2["compact_messages<br/>生成 500 字以内摘要"]
    C -->|否| L
    C2 --> L["provider.chat_stream<br/>模型流式调用"]

    L --> TO["_iter_with_timeout<br/>60 秒无 chunk 则超时"]
    TO --> K["消费 chunk<br/>流式片段"]
    K -->|text_delta| T["RuntimeEvent:text_delta<br/>TUI 流式渲染"]
    K -->|thinking_delta| R["RuntimeEvent:thinking_delta<br/>记录推理内容"]
    K -->|usage| U1["RuntimeEvent:usage<br/>累计 token 用量"]

    K -->|tool_calls| A["追加 assistant tool message<br/>保留 tool_call_id"]
    A --> MR{"超过 MAX_TOOL_ROUNDS=15"}
    MR -->|是| ML["done:工具调用轮次超限"]
    MR -->|否| B["partition_tool_calls<br/>按并发安全性分批"]
    B --> BC{"concurrency_safe"}
    BC -->|是| P1["ThreadPoolExecutor<br/>最多 5 线程并发"]
    BC -->|否| P2["串行执行<br/>避免写操作互相踩踏"]
    P1 --> DL
    P2 --> DL

    DL{"doom-loop 检测<br/>最近 6 次内重复 3 次"}
    DL -->|触发| AB["追加 tool_error<br/>中止本轮工具批次"]
    DL -->|未触发| AP{"requires_approval<br/>是否高风险工具"}
    AP -->|是| CF["确认弹窗<br/>允许 / 总是允许 / 修改 / 拒绝"]
    AP -->|否| BG
    CF --> BG{"background<br/>是否后台任务"}
    BG -->|是| BT["BackgroundTaskManager<br/>返回 task_id"]
    BG -->|否| EX["ToolRegistry.execute<br/>执行确定性 Python 函数"]
    EX --> ER{"工具是否报错"}
    ER -->|是| TE["tool_error<br/>错误回灌给模型"]
    ER -->|否| TR["tool_result<br/>结果回灌给模型"]
    BT --> TR
    TE --> FMT
    TR --> FMT["format_tool_result_for_context<br/>结果超过 8,000 字符落盘"]
    FMT --> O["追加 tool observation<br/>写回 messages"]
    AB --> O
    O --> C

    K -->|无工具调用| G{"Loop Guard<br/>必需工具是否漏调"}
    G -->|漏调且重试小于 2| RT["注入 retry user message<br/>要求直接调用必需工具"]
    RT --> C
    G -->|漏调且重试耗尽| W["追加不可靠警告"]
    W --> D
    G -->|未漏调| D["done event<br/>保存 chat log / scratchpad"]
    ML --> D
```

详版图不是要求一次性读完，而是作为工程细节索引。需要理解大结果处理时，可以看 `format_tool_result_for_context` 这条线；需要理解模型漏调工具时，可以看 `Loop Guard` 这条线；需要理解重复工具调用保护时，可以看 `doom-loop` 这条线。

`run_stream()` 只产出统一的 `RuntimeEvent`（运行时事件）字典。TUI（终端图形界面）、headless wrapper（无界面兼容封装）、sub-agent（子智能体）和测试都消费这些事件，而不是各自重新实现模型调用和工具循环。

两张图共同强调两个设计重点：

- **模型前后都由确定性代码兜底**：TUI 先做记忆召回，runtime 再做必要的上下文压缩；模型返回后执行工具分批、审批、后台任务、大结果落盘和错误回灌。工具 observation（观察结果）写入后尽量保持稳定，避免破坏 prompt cache（提示词缓存）。
- **结束条件不是“模型说完了”**：无工具调用时还要经过 Loop Guard（循环守卫）检查；漏调必需工具会注入 retry user message（纠偏用户消息），最多 2 次，仍失败才带警告结束。

主要事件：

| 事件 | 来源 | 用途 |
|---|---|---|
| `text_delta` | Provider（模型适配层）流式文本 | TUI（终端图形界面）逐行渲染 |
| `thinking_delta` / `thinking` | reasoning chunk（推理片段）/ round（轮次）结束 | 推理展示和 scratchpad（运行追踪文件）记录 |
| `tool_calls` | 模型请求调用工具 | 清除临时流式文字，进入工具执行 |
| `tool_start` | 工具开始 | 展示工具名、参数、spinner（加载动画） |
| `tool_result` / `tool_error` | 工具结束 | 回灌 observation，更新执行摘要 |
| `model_start` | 多轮工具调用的新一轮模型推理 | 恢复“思考中”状态 |
| `compaction` | 上下文被压缩 | 提示消息条数变化 |
| `retry` | Loop Guard（循环守卫）触发 | 强制模型补调用必需工具 |
| `continuation` | `decide_agent_loop` 自动续跑 | 输出截断 / 轮次触顶 / 未完成必需工具 |
| `steered` | 本轮注入转向指令 | TUI 提示；下一跳 model 可见 `<steering>` |
| `usage` | Provider（模型适配层）token（模型令牌）统计 | 状态栏计费/用量 |
| `done` | 最终回答 | 保存 chat log（聊天日志），结束本轮 |
| `turn_cancelled` | 用户取消 / `cancel_check` | Session 进入 `CANCELLED`，可 ResumeTurn |
| `turn_failed` | 未捕获异常（先发事件再 re-raise） | Session 进入 `FAILED`，含 `failure.kind` |

Runtime 终态契约：正常结束发 `done`；取消发 `turn_cancelled`；异常先发 `turn_failed` 再向上抛。工具批次间隙轮询 `cancel_check`。`run_stream(..., resume_from=TurnCheckpoint)` 可跳过已完成的 `tool_call_id`（写操作不可盲目 skip）。

### 1.4a prepare / 取消配对 / 并发保序 / 自动续跑

相对早期「执行时再校验」的实现，当前 CLI loop 对齐了生产级 agent 的几道保护层（产品形态与 coding agent 的 Pi loop 不同，但语义同类）：

| 机制 | 位置 | 行为 |
|---|---|---|
| **prepareToolCall** | `cli/prepare_tool_call.py` + `ToolSurface.prepare_call` + `ToolRegistry.prepare` | 执行前：允许范围 → 存在性 → 温和类型 Convert（如 `"30"`→`30`）→ schema/scope → 过早 `ask_user` 拦截。失败以结构化 `code` 回灌，不进 handler。高风险审批仍在 `execute`。 |
| **并发结果保序** | `_execute_concurrent_batch` | 线程池并发执行，**按原始 tool_call 顺序**写回 messages（不是完成序）。 |
| **取消配对** | `run_stream` catch `AgentCancelled` → `_pair_unanswered_tool_calls` | Ctrl+C 后为未应答的 `tool_call` 补齐 `Operation aborted` toolResult，避免历史出现裸 tool_call，便于 hard resume。 |
| **自动续跑** | `cli/agent_loop.py::decide_agent_loop` | Provider 可发 `finish`（`length` 等）。截断 / 单段轮次触顶 / 必需工具未完成 → 注入续跑 prompt，最多 2 次；与用户「继续」ResumeTurn **分层**。 |
| **Steering** | Session `steering_queue` + `_inject_steering` | 见[(十一)](11_11_Conversation_Turn)；本页只消费 drain 结果。 |

会话层谁消费这些终态、短「继续」与转向如何仲裁，见[(十一) Conversation Turn 会话状态机](11_11_Conversation_Turn)。

---

## 1.5 动态 WorkflowExecutor

`build_turn_runtime()` 判断任务需要多阶段执行时，不进入单一 direct loop，而是让 planner 生成 phases/tasks，再交给 `WorkflowExecutor`：

- 总任务数最多 24；任务可声明 `depends_on`。
- 同一 phase 内无依赖 task 使用内部 `WORKFLOW_TASK_AGENT` 并行执行，最多 16 路；有依赖的 task 按批次顺序执行。
- adaptive workflow 可在阶段之间根据真实结果重写剩余计划，最多适配 4 次。
- workflow run、step 和 event 会持久化，可保存、修订和恢复。
- 直接 `delegate_to_research/analysis/trading` 仍是同步单委派；并行能力来自 `WorkflowExecutor`，不是这三个公开工具本身。

Planner 可为每个 task 提供 `rationale`、`success_criteria` 和 `risk_guard`；这些字段随 step 持久化、进入
执行上下文，并在用户批准计划前显示目标、验收标准和边界。步骤完成后，executor 从工具状态提取压缩的
`handoff_state`，保留筛选、推荐评估、研报和攻防决策的最新候选证据，而不是依赖 sub-agent 自然语言转述。

最终 synthesis 会把去重后的 handoff 作为优先证据，并按股票代码合并质量分、行动状态、风险和下一步为
`candidate_conclusion`。若最终模型空响应或异常，确定性 fallback 仍从同一份 handoff 恢复候选结论；
`new_buy_allowed=false`、`research_only` 或候选护栏阻断时，汇总不得改写成直接买入建议。

---


## 2. Provider（模型适配层）抽象

Provider（模型适配层）接口定义在 `cli/providers/base.py`：

```python
class LLMProvider:
    def chat(self, messages, tools, system_prompt="") -> dict: ...
    def chat_stream(self, messages, tools, system_prompt="") -> Generator[dict, None, None]: ...
    @property
    def name(self) -> str: ...
```

Provider（模型适配层）的职责是把不同模型 SDK（软件开发工具包）的响应转换成统一 chunk（流式片段）：

- `text_delta`：普通文本。
- `thinking_delta`：DeepSeek 等模型返回的 reasoning（推理内容）。
- `tool_calls`：标准化为 `{"id", "name", "args"}`。
- `usage`：输入/输出 token（模型令牌），以及可用时的 cache read/write token（缓存读写令牌）。

### 滑动提示词缓存 (Sliding Prompt Caching)

Claude Provider（`cli/providers/claude.py`）只在两个边界添加 ephemeral cache marker：

1. system prompt 的内容块。
2. 当前请求**最后一条消息**的最后一个内容块；这条消息可以是 user、assistant 或 tool。

它不会给历史中的每条用户、助手和工具消息都加 marker。边界随对话末尾向后推进，可提高稳定前缀的缓存命中并降低重复输入成本和 TTFT，但具体命中率、成本节省和时延收益由 Anthropic 服务端、模型与上下文变化决定，代码不承诺固定比例。

流式响应会从 usage 中记录 `cache_read_input_tokens` 和 `cache_creation_input_tokens`，供 TUI 展示实际缓存读写量。

当前 CLI（命令行）主要 provider（模型适配层）：

| Provider（模型适配层） | 文件 | 说明 |
|---|---|---|
| Claude | `cli/providers/claude.py` | Claude tool_use / tool_result 双向转换及滑动 Prompt 缓存 |
| OpenAI-compatible（OpenAI 兼容接口） | `cli/providers/openai.py` | OpenAI、Qwen、Kimi 等兼容端点 |
| DeepSeek V4 | `cli/providers/deepseek.py` | 官方 Chat API；1M 上下文，支持 `off/low/high/max` 思考强度 |
| Gemini | `cli/providers/gemini.py` | Gemini function calling 适配 |
| Fallback（故障切换） | `cli/providers/fallback.py` | 限流、超时、服务端错误时切换备用 provider（模型适配层） |

OpenAI-compatible provider（OpenAI 兼容模型适配层）有三类兼容处理：

1. 首次调用携带 `stream_options`、`tool_choice`、`frequency_penalty`。
2. 第三方端点不支持时逐步去掉不兼容参数。
3. 对把工具调用输出成 `<tool_call>...</tool_call>` 文本的模型做兜底解析。

本地或云端 `provider_name=deepseek` 配置会构造独立的 `DeepSeekProvider`，未显式填写 `base_url` 时使用官方 `/v1`。只有官方 V4 才显式发送 `thinking` / `reasoning_effort` 并使用 1M 上下文、32K 输出预算；自定义代理保持普通 OpenAI-compatible 参数。工具调用、自动续写和 Loop Guard 纠偏都会保存 assistant 的 `reasoning_content`，即使该段只有推理、尚无正文也不会丢失历史。官方旧名称 `deepseek-chat` / `deepseek-reasoner` 会迁移到 Flash，并分别保留 `off` / `high` 语义。

流式读取由 `_iter_with_timeout()` 包装：生产者 daemon thread（守护线程）负责读 stream（流式响应），主线程从 queue（队列）取 chunk（流式片段）；60 秒无新 chunk 就抛出超时，避免 TCP 半开连接把 TUI 卡死。

模型元数据由 `cli/model_registry.py` 和 `cli/model_metadata.py` 维护，覆盖 context window（上下文窗口）、reasoning（推理能力）和成本显示：

- `wyckoff model cost <id> --context-window N` 可以显式保存模型上下文窗口。
- 未显式配置时，`infer_context_window()` 会按模型名推断常见窗口；未知模型默认按 64K token（令牌）处理。
- `FallbackProvider`（故障切换模型适配层）按默认模型和 fallback（备用模型）顺序尝试，只在限流、超时、网络错误和服务端错误等可恢复异常上切换；TUI 状态栏显示实际活跃模型。默认模型发生可恢复错误后，无法构造的备用配置会记录并跳过，所有备用都不可用时仍返回默认模型的原始错误。

---


返回 [系列索引](11_Tech_Agent_Design)
