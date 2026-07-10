# (八) Scratchpad 运行追踪与可观测性

`cli/scratchpad.py` 为 direct `AgentRuntime` 的 CLI（命令行）/ TUI（终端图形界面）turn（对话轮次）写一份 JSONL trace（逐行 JSON 运行轨迹）到 `~/.wyckoff/scratchpad/`。

记录内容：

| 事件 | 字段 |
|---|---|
| `init` | 用户输入、session_id |
| `thinking` | 模型 reasoning（推理内容） |
| `tool_result` | 工具名、参数、结果、耗时、状态 |
| `compaction` | 压缩前后消息数 |
| `final` | 最终回复、token、耗时 |
| `error` | 异常信息 |

脱敏按字段名正则执行；`api_key`、`token`、`password`、`secret`、`authorization`、`cookie` 等敏感键对应的值会被替换。它不是对任意自由文本做秘密扫描。

Scratchpad（运行追踪文件）独立于 SQLite chat log（本地聊天日志）：即使中途崩溃、工具超时或长任务异常，也能留下足够证据复盘“模型为什么这样回答”。

动态 workflow 的边界不同：scratchpad 当前只记录 workflow 的 init/final，详细 phase、step 和 task 事件写入 `workflow_run` / `workflow_event` 存储。由后台任务完成通知触发的系统通知 turn 不创建 scratchpad。

---


---
返回 [系列索引](11_Tech_Agent_Design)
