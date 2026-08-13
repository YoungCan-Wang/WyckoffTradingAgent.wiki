# (六) 后台长任务与通知唤醒

后台任务在 `cli/background.py`，由 TUI（终端图形界面）初始化并注入 `ToolRegistry`（工具注册表）。

适合耗时较长但不应该阻塞对话的工具：

- `screen_stocks`：全市场漏斗。
- `generate_ai_report`：AI 深度研报。
- `generate_strategy_decision`：攻防决策。
- `evaluate_recommendation_events`：只读评估近期推荐事件及命中表现。`signal_observations` 按 `id` 稳定分页，避免 1000 行截断；同日 observation 缺失时使用 tracking 行内字段补足。报告输出覆盖率、单维度及“水温 × 信号/行业”切片，10-29 个成熟样本仅 watch、至少 30 个才可评价，且不直接产生交易许可。
- `run_backtest`：策略回测。

A 股日漏斗会在 Step2.75 计算动态影子分：基础影子质量结合相同信号、相同市场水温的历史健康度，满足样本、结构和风险清单后最多补 1 个 Step3 复核席位。该“晋级”只扩大 AI 复核范围，不写正式推荐，不绕过跨日确认、市场闸门或 OMS。

执行方式：

```mermaid
flowchart TD
    A["模型调用 background tool"] --> B["ToolRegistry.submit"]
    B --> C["BackgroundTaskManager 后台任务管理器创建 task 任务"]
    C --> D["daemon thread 守护线程执行真实函数"]
    B --> E["立即返回 task_id 任务编号给模型"]
    D --> F["progress callback 进度回调更新 TUI 终端图形界面面板"]
    D --> G["on_complete 完成回调注入通知"]
```

任务内部可通过 `utils.progress` 上报 stage（阶段）、detail（细节）、progress（进度）。TUI 顶部的 `BackgroundTaskPanel`（后台任务面板）展示活跃任务，用户可以继续提问。

### 结构化系统通知 (`[SYSTEM NOTIFICATION]`)
后台任务运行完毕后，系统通过注入 `[SYSTEM NOTIFICATION]` 的方式唤醒并驱动 Agent Loop：
* **通知格式**：任务的执行报告会被格式化为类似 `` `[SYSTEM NOTIFICATION - NOT USER INPUT]\n<task-notification>\n...\n</task-notification>` `` 的结构注入到会话历史中。
* **规避幻觉**：这种前缀和 XML 标签可明确告知模型该内容并非来自用户的即时输入，防止模型产生角色幻觉（如误以为是用户在发问），从而让模型能够自然地在对话中总结后台任务的产出并主动汇报用户。

---


### 7.3 后台任务唤醒与 Workflow 等待边界

- 工具后台任务完成后先进入 `ConversationSession.input_queue`（`system_notification`）。TUI 空闲时立即唤醒 Agent；若当前 turn 正在运行，则在本轮结束后处理。
- `[SYSTEM NOTIFICATION]` 会追加到消息尾部，不会插到会话最前端；系统通知 turn 本身不创建 scratchpad，失败后也不进入 ResumeTurn。
- 整条动态 workflow 也可由 TUI 自动提交到后台运行，这与单个 `background=True` 工具是两层机制。
- `WorkflowExecutor` 遇到返回 `task_id` 的后台工具时，会最多等待 45 秒尝试衔接结果；直接 `delegate_to_*` 不负责等待，仍由主 Agent 通过通知或 `check_background_tasks` 继续。

通知格式示例：

```markdown
[SYSTEM NOTIFICATION - NOT USER INPUT]
<system-reminder>
  <task-notification>
    <task-id>task_202606211500</task-id>
    <tool-name>screen_stocks</tool-name>
    <status>completed</status>
    <summary>Found 4 candidate stocks matching Wyckoff Spring patterns.</summary>
  </task-notification>
</system-reminder>
```

---
返回 [系列索引](11_Tech_Agent_Design)
