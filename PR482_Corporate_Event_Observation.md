# PR #482 公司事件观察（待合并）

本页描述 cursor/corp-halt-scan-a967 中待审核能力，不代表 main 或已发布包已经上线。
验收记录以 PR #482 为准；本页不是生产启用公告。

CLI/MCP/读盘室的 scan_corporate_events 是有限来源48小时观察，不是公告全量核对或交易信号。
来源为东方财富四个关键词（每词最多两页）和财联社最新批次，计划北京时间08:15、19:40独立调度，可能延迟。

request_status/source_status 区分正常、部分成功、不可用；第一页成功而第二页失败时保留第一页。
failed_pages 标记失败页，rejected_items 计数坏记录；coverage_status 只有 unknown/possibly_truncated，不宣称覆盖完整。

收购事件与停牌独立判断。related_codes 保留多标的；subject_status 为 single_candidate、ambiguous、conflict 或 unknown，
不能擅自选择第一只。计划复牌属于 halt_status=resume_announced，event_status=resumption_announced（终止或否认优先）。
effective_date 仅是上海日历日期，不是已经复牌或可下单证明。下一交易日、非法日期或缺失发布日期无法推算时留空。

MCP 业务桥迁往 agents 后仍保留写调用同步执行、串行锁和默认禁止写入的边界。
真实来源验收与离线CI分开，通知API接受不等于人工已读。
本轮不增加跨运行去重、持久化通知台账、候选评分、仓位或OMS改动。

详细契约位于仓库 docs/CORPORATE_EVENT_SCAN.md；本页不保存冻结回测数字。
