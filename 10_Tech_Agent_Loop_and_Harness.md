# 10. Agent Loop 与 Harness 设计

本文记录 Wyckoff-Analysis 当前对话 Agent 的执行闭环，以及 2026-04 这轮针对“模型只给计划、不真正调用工具”问题所做的修正。

---

## 1) 设计目标

当前 Agent 不是一个单纯的“问答模型封装”，而是一个必须完成以下闭环的执行器：

1. 接收用户自然语言请求
2. 判断是否必须先获取真实数据
3. 通过工具拿到数据
4. 将工具结果回灌给模型
5. 基于真实数据输出最终结论

因此，**“模型输出了一段看起来合理的文字”不等于任务完成**。  
对持仓、信号、大盘、推荐等数据型请求，Agent 的完成条件是：**先调对工具，再给答复**。

---

## 2) 当前实现结构

### 2.1 三栈 Agent Runtime

项目当前维护三条交互式 Agent 栈：

- **React Web / CF Pages 栈** — 主力 Web 端
  - 入口：`web/apps/web/src/lib/chat-agent.ts`
  - 运行时：Vercel AI SDK `generateText`（`maxSteps=10`）
  - 边缘代理：CF Pages Functions（`web/functions/api/llm-proxy/`）
- **Streamlit / ADK 栈** — 维护模式，保留历史入口与单股/导出等能力
  - 入口：`streamlit_app.py`
  - 运行时：Google ADK `LlmAgent` + `Runner`
- **Terminal / TUI / 自定义 loop 栈** — 完整能力
  - 入口：`cli/__main__.py`
  - UI：`cli/tui.py`
  - Loop：`cli/agent.py`
  - Provider：`cli/providers/*`

三条栈共用核心金融工具与研究能力，但运行时机制不同：

- React Web 栈偏 CF Pages 边缘部署、模型快速切换、DeepSeek R1 兼容
- Streamlit 栈在 MVP 阶段支撑了产品验证，已不再迭代
- Terminal 栈偏本地终端、provider fallback、后台任务、Agent 记忆和命令式扩展

本文聚焦的是 **Terminal 栈的 loop / harness 设计**。  
`tests/test_chat_agent_e2e.py` 更接近 Streamlit/ADK 栈的 prompt routing smoke test。

### 2.2 CLI/TUI 双 loop

项目里目前存在两套运行中的 Agent loop：

- `cli/agent.py`
  负责传统 CLI 场景的流式执行循环。
- `cli/tui.py`
  负责 Textual 全屏终端界面的流式执行循环。

两者都遵循同一模式：

1. `provider.chat_stream(...)` 流式读 chunk
2. 收集 `text_delta` / `thinking_delta` / `tool_calls` / `usage`
3. 若检测到 `tool_calls`，执行工具并继续下一轮
4. 若没有 `tool_calls`，此前版本会直接把文本当最终答案返回

此前问题就出在第 4 步。

### 2.3 Provider 抽象层

- `cli/providers/base.py`
  统一定义 `chat()` / `chat_stream()` 接口
- `cli/providers/openai.py`
  当前 OpenAI-compatible provider，支持工具调用和针对部分第三方模型的 `<tool_call>` 文本兜底
- `cli/providers/fallback.py`
  多模型失败切换

Provider 只负责“把上游模型的输出翻译成统一 chunk”，**不负责决定本轮是否真正完成**。  
“完成判定”必须放在 loop 层。

### 2.4 ToolRegistry

- `cli/tools.py`

它负责三件事：

1. 暴露工具 schema 给模型
2. 执行工具
3. 统一处理后台任务、tool context 和工具显示名

loop 不需要理解业务细节，只要知道：
- 当前这一轮模型有没有发起工具调用
- 调用的工具名是什么
- 工具结果已经被回灌到消息列表

---

## 3) 本轮事故的根因

事故现象：
- 用户先问“我的持仓有什么”
- 下一句跟一句“做一下体检”
- 模型只返回了一段“计划：1. 逐只体检 2. 汇总建议 现在开第一刀”
- Agent 将这段计划当成最终答案收工

根因不是 stream 崩溃，也不是工具执行失败，而是：

1. prompt 明确要求“持仓体检必须先调 `diagnose_portfolio`”
2. 但 loop 的完成条件仍然是“本轮没收到 `tool_calls` 就结束”
3. 当某些模型只给计划、不发工具调用时，loop 缺少 incomplete-turn guard

换句话说，**模型失手只是触发器，loop 的收尾判定过宽才是根因**。

---

## 4) 2026-04 的修正方案

### 4.1 新增共享 guard：`cli/loop_guard.py`

本轮新增了一个共享模块，用来把“哪些请求必须先调工具”从 prompt 文案中提升为 loop 级约束。

核心能力：

- `resolve_turn_expectation(messages)`
  从当前用户输入 + 最近上下文推断本轮是否存在 mandatory tool
- `missing_required_tool(expectation, used_tools)`
  判断当前回合是否还没完成该 mandatory tool
- `build_retry_user_message(...)`
  当模型跳过必需工具时，生成一条内部补救指令，要求模型立刻执行
- `build_retry_exhausted_warning(...)`
  当重试预算耗尽时，给最终答复加上“不可靠”警告

目前落地的硬约束场景：

- 持仓列表查询 → `portfolio(mode=”view”)`
- 持仓体检 / 审判 → `portfolio(mode=”diagnose”)`
- 对”做一下体检”这类上下文依赖型 follow-up，会结合最近对话判断是否仍在讨论持仓

### 4.2 Loop 不再把“计划文本”当完成

`cli/agent.py` 和 `cli/tui.py` 现在都会：

1. 在一个用户 turn 开始时解析 `expectation`
2. 记录本 turn 已执行过的工具名
3. 如果模型本轮没有发工具调用，且 mandatory tool 还没执行：
   - 不判定完成
   - 注入一条内部 user prompt
   - 自动继续下一轮

内部补救指令的目标很明确：
- 不要重复计划
- 先调用指定工具
- 基于工具结果继续回答

### 4.3 重试预算

为了避免模型 stubborn loop 或无限自嗨：

- `cli/agent.py`：`MAX_INCOMPLETE_TOOL_RETRIES = 2`
- `cli/tui.py`：`_MAX_INCOMPLETE_TOOL_RETRIES = 2`

策略是：

1. 优先自动纠偏
2. 纠偏两次仍失败，则保留最终文本
3. 但在文本前明确加警告：模型没有调用必需工具，回答可能不可靠

这比“静默结束”更安全，也更便于排查。

---

## 5) Harness 设计

### 5.1 为什么要单独做 deterministic harness

原有 `tests/test_chat_agent_e2e.py` 属于“真实模型 + mock 工具”的 prompt routing / persona smoke test。  
它能帮助观察：

- 模型会不会路由到某个工具
- 回复风格是否像 Wyckoff

但它不适合验证 loop 级故障，因为：

- 依赖真实模型，结果天然波动
- 依赖外部 API key 和网络
- 很难稳定复现“第一轮只给计划、第二轮才补工具”这种时序问题

所以本轮新增了一套 **loop harness**。

### 5.2 新增测试 harness

新增文件：

- `tests/helpers/agent_loop_harness.py`

里面有三个核心部件：

- `ScriptedProvider`
  用脚本化 round 重放 `chat_stream()` 输出，可精确控制每一轮返回什么 chunk
- `StubToolRegistry`
  用最小接口模拟 `schemas()` 和 `execute()`
- `AgentLoopHarness`
  直接调用 `cli.agent.run()`，收集：
  - provider round 调用
  - tool_call 事件
  - tool_result 事件
  - 最终 messages
  - 最终返回文本

这套 harness 的目标不是测试模型，而是测试 **loop 作为状态机是否正确推进**。

### 5.3 当前覆盖的回归案例

新增文件：

- `tests/test_agent_loop.py`

当前覆盖的关键回归：

1. 上下文跟进型”做一下体检”能够识别为 `portfolio(mode=”diagnose”)`
2. 模型第一轮只给计划时，loop 会自动补救并继续执行工具
3. 模型直接口胡持仓列表时，loop 会强制补 `portfolio(mode=”view”)`
4. 非 mandatory tool 场景不会被误触发重试
5. 当模型连续两次不执行工具时，会输出显式 warning，而不是静默成功

---

## 6) 本轮验证结果

已完成的本地验证：

- `pytest tests/test_agent_loop.py -q`
  - 结果：`5 passed`
- `python3 -m py_compile`
  - 校验文件：`cli/agent.py`、`cli/tui.py`、`cli/loop_guard.py`、`tests/helpers/agent_loop_harness.py`、`tests/test_agent_loop.py`
  - 结果：通过

这说明：

- 新的 guard 能稳定拦住“计划文本被误判为最终答案”
- loop harness 能稳定复现并验证该问题
- TUI/CLI 共享规则，没有再各修各的

---

## 7) 后续扩展建议

当前 mandatory tool 规则只先固化了最容易出事故的持仓链路。后续可继续往下扩：

- 大盘水温查询 → 强制 `get_market_overview`
- 信号池查询 → 强制 `query_history(type="signal")`
- 推荐跟踪查询 → 强制 `query_history(type="recommendation")`

更进一步的方向：

1. 在 provider 层记录 `finish_reason`
2. 将 loop guard 命中次数、补救次数写入结构化日志
3. 在 harness 中增加 provider failover、tool error、background task 等时序回归

原则始终不变：

**Prompt 可以劝模型，loop 必须约束模型。**  
真正的可靠性，不来自“希望模型听话”，而来自“即使它失手，状态机也能把任务拉回正轨”。
