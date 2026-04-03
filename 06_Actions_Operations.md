# 06. GitHub Actions 运维手册

本文用于快速定位“定时任务为什么没跑/跑挂了”。

---

## 1) 当前工作流

### Wyckoff Funnel
- 工作流名：`Wyckoff Funnel`
- 调度：北京时间 **周日到周四 18:25**
- UTC cron：`25 10 * * 0-4`
- 主脚本：`scripts/daily_job.py`

### Premarket Risk
- 工作流名：`Premarket Risk`
- 调度：北京时间 **周一到周五 08:28**
- UTC cron：`28 0 * * 1-5`
- 主脚本：`scripts/premarket_risk_job.py`

### Backtest Grid（手动 / 定时研究）
- 工作流名：`Backtest Grid`
- 触发方式：`workflow_dispatch` 手动 + `schedule` 每月 1 号和 15 号自动（UTC 20:00）
- **三阶段架构**（v2.1 重写）：
  1. **fetch**（单 job）：拉取全量行情数据 → 导出 `hist_full.csv.gz` + `benchmark_main.csv` 为 artifact
  2. **grid**（16 并行 job，needs: fetch）：下载快照 artifact，离线回测（无网络请求）
  3. **notify**（单 job，needs: grid）：汇总结果 → 飞书 webhook 通知
- 参数矩阵：`hold_days=[5,6,7,8] × stop_loss=[-6,-7,-8,-9]`，均启用 `--regime-filter`
- 主脚本：`scripts/backtest_runner.py`
- **设计背景**：tushare 最多允许 2 个 IP 同时访问且共享 500 次/分钟限额。16 个并行 runner 同时请求会触发 IP 超限。两阶段设计确保只有 1 个 IP 访问 tushare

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

3. **tushare IP/频率限制**
- 典型日志：`您的IP数量超限，最大数量为2个！` 或 `每分钟最多访问该接口N次`
- 原因：多个并行 job 同时请求 tushare
- 解决：确保使用两阶段快照架构（fetch → grid），不要让多个 job 同时调 tushare

4. **Backtest Grid 快照缺失**
- 典型日志：`snapshot missing file: .../hist_full.csv.gz`
- 原因：Phase 1 fetch job 导出路径与 Phase 2 grid job 下载路径不匹配
- 排查：检查 `upload-artifact` 的 `path` 和 `download-artifact` 的 `path` 是否对齐

5. **通知失败**
- 飞书 webhook 失效或限流导致推送失败

6. **Step4 跳过**
- 未配置 `SUPABASE_USER_ID` 或 Telegram 参数时，Step4 会按设计跳过

---

## 4) 运维建议

- 每次策略参数改动后，先手动触发 workflow 做一次 dry run
- 保留并检查 Artifacts 日志
- 关键版本变更后，固定 snapshot 做一轮回测复核
