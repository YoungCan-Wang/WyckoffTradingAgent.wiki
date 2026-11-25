# (二) 工具调度与高风险确认

CLI（命令行）工具系统在 `cli/tools.py`：

- `TOOL_SCHEMAS`：给模型看的 JSON Schema（JSON 格式工具参数协议）。
- `ToolSpec`：工具元数据，包括中文展示名、是否并发安全、是否需要确认、是否后台执行。
- `ToolRegistry`：工具注册表，负责 provider（模型适配层）/ context（上下文）注入、确认回调、后台任务提交和实际执行。
- `ToolContext`：工具上下文，跨工具共享 `state`、`provider`、`registry`、`on_progress`，也是 sub-agent（子智能体）委派的桥。

CLI（命令行）当前注册工具（以 `cli/tools.py` 为准）：

| 类型 | 工具 |
|---|---|
| 金融分析 | `search_stock_by_name`、`analyze_stock`、`portfolio`、`get_market_overview`、`get_market_history`、`screen_stocks`、`scan_slow_bull`、`generate_ai_report`、`generate_strategy_decision`、`query_history`、`evaluate_recommendation_events`、`run_backtest`、`research_hypothesis` |
| 风控 / 诊断 | `reassess_profile`、`diagnose_backend` |
| 数据修改 | `update_portfolio`、`record_trade_fill` |

`update_portfolio` 的 `add` 必须带合法建仓日 `buy_dt`（`YYYYMMDD` 或 `YYYY-MM-DD`），用户没说日期就先问，禁止猜今天。`update` 只改已有持仓的股数/成本，目标不存在时报错，不会在空账本插入无日期记录。`record_trade_fill` 按成交增量摊薄：已有仓空日期不覆盖原 `buy_dt`；对新仓则必须有合法建仓日，不能插入无日期多头。
| 后台任务 | `check_background_tasks` |
| 交互 / Skill（技能） | `ask_user_question`、`execute_skill` |
| Sub-agent（子智能体）委派 | `delegate_to_research`、`delegate_to_analysis`、`delegate_to_trading` |
| 本地工具 | `exec_command`、`read_file`、`write_file`、`browser_research`（本机 Chrome CDP） |

调度策略：

- **prepare 预检**：`ToolRegistry.prepare` → `ToolSurface.prepare_call` 在真正执行前做存在性、温和类型 Convert、schema/scope 校验；Runtime 还会拦过早 `ask_user_question`。失败以结构化错误回灌模型。
- `concurrency_safe=True`（并发安全）的工具可在同一轮连续工具调用中并行执行，最大 `ThreadPoolExecutor(max_workers=5)`；**结果按原始 tool_call 顺序写回** messages。
- 非并发安全工具串行执行，避免写操作、后台任务或外部副作用互相踩踏。
- `requires_approval=True`（需要用户审批）的工具在 TUI 中弹确认框：允许一次、总是允许、修改后执行或拒绝（审批在 `execute`，不在 prepare）。
- `background=True`（后台执行）且 TUI 注入了 `BackgroundTaskManager`（后台任务管理器）时，工具立即返回 `task_id`（任务编号），实际任务在 daemon thread（守护线程）中运行。

当前并发安全工具：

`search_stock_by_name`、`analyze_stock`、`portfolio`、`get_market_overview`、`get_market_history`、`query_history`、`research_hypothesis`、`reassess_profile`、`diagnose_backend`、`execute_skill`

当前高风险确认工具：

`update_portfolio`、`record_trade_fill`、`exec_command`、`write_file`

### 高风险二次确认与 `ask_user_question`

为了防止模型越权执行高风险工具，`ToolRegistry` 先反向扫描历史中的 `ask_user_question` 工具结果；已有明确同意时直接放行。尚未确认时再分两条路径：

1. **TUI 交互审批**：配置 confirm callback 时，直接弹出“允许一次 / 总是允许 / 修改后执行 / 拒绝”。
2. **显式问答确认**：没有 callback 的 headless 场景会阻断高风险调用，并要求模型先向用户解释风险、调用 `ask_user_question` 获取同意。

确认结果只扫描 role 为 `tool` 且 name 为 `ask_user_question` 的历史消息，不会把任意普通用户文字当作审批。当前识别词为：`确认`、`允许`、`继续`、`执行`、`yes`、`ok`、`allow`、`confirm`、`opt_0`。

当前后台工具：

`screen_stocks`、`scan_slow_bull`、`generate_ai_report`、`generate_strategy_decision`、`evaluate_recommendation_events`、`run_backtest`

---
返回 [系列索引](11_Tech_Agent_Design)
