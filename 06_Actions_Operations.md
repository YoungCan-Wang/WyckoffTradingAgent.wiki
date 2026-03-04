# 06. GitHub Actions 运维手册

本文用于快速定位“定时任务为什么没跑/跑挂了”。

---

## 1) 当前工作流

### Wyckoff Funnel
- 工作流名：`Wyckoff Funnel`
- 调度：北京时间 **周日到周四 18:30**
- UTC cron：`30 10 * * 0-4`
- 主脚本：`scripts/daily_job.py`

### Premarket Risk
- 工作流名：`Premarket Risk`
- 调度：北京时间 **周一到周五 08:30**
- UTC cron：`30 0 * * 1-5`
- 主脚本：`scripts/premarket_risk_job.py`

### Backtest Grid（手动研究）
- 工作流名：`Backtest Grid`
- 触发方式：`workflow_dispatch` 手动触发
- 参数矩阵：`hold_days=[5,6,7,8] × stop_loss=[-6,-7,-8,-9] × take_profit=0`
- 主脚本：`scripts/backtest_runner.py`

---

## 2) Secrets 建议清单

最小可运行（主线）：
- `FEISHU_WEBHOOK_URL`
- `GEMINI_API_KEY`
- `TUSHARE_TOKEN`

可选增强：
- `GEMINI_MODEL`
- `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE_KEY` / `SUPABASE_USER_ID`
- `TG_BOT_TOKEN` / `TG_CHAT_ID`
- `TAVILY_API_KEY` / `SERPAPI_API_KEY`

说明：Actions 使用 Secrets 注入环境变量，不读取你本地开发机 `.env`。

---

## 3) 常见失败点

1. **Secret 缺失/失效**
- 典型日志：`配置缺失: ...` 或模型调用失败

2. **数据源波动/超时**
- 典型现象：运行时间显著拉长、部分批次超时

3. **通知失败**
- 飞书 webhook 失效或限流导致推送失败

4. **Step4 跳过**
- 未配置 `SUPABASE_USER_ID` 或 Telegram 参数时，Step4 会按设计跳过

---

## 4) 运维建议

- 每次策略参数改动后，先手动触发 workflow 做一次 dry run
- 保留并检查 Artifacts 日志
- 关键版本变更后，固定 snapshot 做一轮回测复核
