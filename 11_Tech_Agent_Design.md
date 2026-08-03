# Wyckoff Agent 工作机制

本页只说明专题边界。十一篇章节的完整导航由左侧 Sidebar 统一维护，避免首页、索引页和侧栏各复制一份目录。
术语定义统一查主仓库
[GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md)。

## 三条运行通道

| 通道 | 运行时 | 编排边界 |
|------|--------|----------|
| React Web / Cloudflare Worker | Vercel AI SDK `streamText` | Worker 内独立工具循环，不复用 Python Agent Runtime |
| CLI / TUI | `ConversationSession` + `AgentRuntime` / `WorkflowExecutor` | 会话 Turn 状态机仲裁「继续」；支持直接 ReAct、多阶段 workflow、后台任务、记忆、压缩和委派 |
| MCP Server | FastMCP stdio | 只暴露工具；对话循环由外部客户端负责 |

三端共享金融业务语义，但并非共享一份运行时代码。Python CLI / MCP 使用 `agents/*_tools.py`，Web 使用
`web/packages/shared/src/chat-tools.ts`。

## 专题如何分工

- Runtime 页面解释模型循环、TurnOutcome 终态事件与 Provider 适配。
- Conversation Turn 页面解释会话层 Turn 生命周期、「继续」仲裁与 Resume 分层；不要与 Runtime 主循环混为一层。
- Tool Registry 页面解释工具注册、高风险审批和二次确认。
- Context、Memory 页面分别解释单会话压缩与跨会话记忆，不能混为一层。
- Loop Guard 页面解释重试纠偏与死循环拦截。
- Background Tasks、Sub-Agent、Scratchpad 页面分别解释异步执行、委派和可观测性。
- Platform Channels 页面比较 Web、MCP、Skills 的能力边界。
- Sandbox Code Execution 页面解释读盘室云端沙箱工具的异步执行链路与隔离、成本取舍。

主仓库 [docs/ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md)
维护当前模块、入口与工具数量；各专题只解释机制和设计取舍，不重复维护易变化的清单。
