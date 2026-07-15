# GitHub Actions 运维

本篇是定时任务排障指南——"任务为什么没跑"或"跑挂了怎么查"。

当前 `main` 有 23 个 workflow：12 个定时任务、10 个仅手动任务和 1 个 CI。`.github/workflows/` 是完整清单的唯一真源；[docs/ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md) 只提供架构概览。

---

## 术语速查

| 英文术语 | 中文释义 |
|---|---|
| Workflow | GitHub 自动任务，一组按计划或手动触发的步骤 |
| UTC cron | UTC 时区定时表达式，GitHub Actions 用它决定触发时间 |
| Secret | 密钥变量，用来存 API Key、Webhook 等敏感配置 |
| Variable | 普通配置变量，不适合放密钥 |
| Dry run | 试运行，只验证流程和输入，不执行真实副作用 |
| Artifact | 运行产物，Actions 结束后可下载的日志或报告 |
| Step | 工作流里的单个执行步骤 |
| Job | 工作流里的一组步骤，可独立运行 |

所有 workflow 都显式声明最小 `GITHUB_TOKEN` 权限。手动输入必须先通过 step `env` 传入并校验，不能直接插值到 shell；A 股主漏斗与手动 Step4 共用 `step4-oms-a-share` 并发组，避免两个入口同时进行 OMS 检查和执行。

---

## 1. 当前定时任务

只有配置了 `schedule` 的 workflow 才由 GitHub 自动跑。`Premarket Risk` 不再使用 GitHub `schedule`，
改由 Codex Automation 在工作日 08:20 调用 `workflow_dispatch`；Actions 页面仍可手动补跑。

| 任务 | 北京时间 | UTC cron（UTC 定时表达式） | 主脚本 |
|------|---------|----------|--------|
| Wyckoff Funnel HK | 周一-周五 16:35 | `35 8 * * 1-5` | `scripts/market_funnel_job.py --market hk` |
| Sector Continuity Report | 周一-周五 16:10 | `10 8 * * 1-5` | `scripts/sector_continuity_report.py` |
| Wyckoff Funnel | 周日-周四 17:17 | `17 9 * * 0-4` | `scripts/daily_job.py` |
| Review List Replay | 周一-周五 19:25 | `25 11 * * 1-5` | `scripts/review_list_replay.py` |
| Tail Buy | 周一-周五 14:40 | `40 6 * * 1-5` | `scripts/tail_buy_intraday_job.py` |
| Theme Radar Weekly | 周五 21:10 | `10 13 * * 5` | `scripts/theme_radar_job.py` |
| Pattern Replay Reprice | 周一-周五 23:00 | `0 15 * * 1-5` | `scripts/recommendation_tracking_reprice_job.py` |
| Signal Feedback | 周一-周五 23:30 | `30 15 * * 1-5` | `scripts/signal_feedback_job.py` |
| Wyckoff Funnel US | 周二-周六 05:35 | `35 21 * * 1-5` | `scripts/market_funnel_job.py --market us` |
| US Recommendation Performance | 周二-周六 06:15 | `15 22 * * 1-5` | `scripts/us_recommendation_performance_job.py` |
| DB Maintenance | 周二-周六 06:20 | `20 22 * * 1-5` | `scripts/db_maintenance.py` |
| Strategy Reflection | 周二-周六 00:10 | `10 16 * * 1-5` | `scripts/strategy_reflection_job.py` |

### 手动触发任务

| 任务 | 触发方式 | 主脚本 |
|------|----------|--------|
| Premarket Risk | Codex Automation 工作日 08:20 调用 `workflow_dispatch`，也可手动补跑 | `scripts/premarket_risk_job.py` |
| Backtest Grid CN | `workflow_dispatch` | `python -m scripts.backtest_runner` |
| Backtest Grid HK | `workflow_dispatch` | `scripts/hk_backtest_strategy_replay.py` |
| Backtest Grid US | `workflow_dispatch` | `scripts/us_backtest_strategy_replay.py` |
| Holding Diagnosis | `workflow_dispatch` | `scripts/holding_diagnosis_job.py` |
| Recommendation Backfill | `workflow_dispatch` | `scripts/backfill_recommendation_tracking.py` |
| Step4 From Supabase | `workflow_dispatch` | `scripts/step4_from_supabase.py` |
| Web Quant Jobs | `workflow_dispatch` | `scripts/web_background_job.py` |
| Wyckoff Input Preview | `workflow_dispatch` | `scripts/daily_job.py` preview mode |
| Single Symbol Funnel Diagnosis | `workflow_dispatch` | `scripts/single_symbol_funnel_diagnosis.py` |

上表只列“没有 GitHub schedule”的 workflow。12 个 GitHub 定时任务也全部支持 `workflow_dispatch`，可在 Actions 页面手动补跑；`Premarket Risk` 由 Codex Automation 调度，`CI` 由代码事件触发，单独计数。

### Wyckoff Funnel 与 Signal Feedback 的关系

```mermaid
sequenceDiagram
  participant Funnel as Wyckoff Funnel 17:17
  participant DB as Supabase
  participant Feedback as Signal Feedback 23:30
  Funnel->>DB: 读取上一轮 health / registry
  Funnel->>Funnel: 跑漏斗、AI 研报、OMS、尾盘 post_close_review
  Funnel->>DB: 写 signal_observations
  Feedback->>DB: 读 signal_observations
  Feedback->>DB: 写 outcomes / health / registry，并生成策略归因报告
  Note over DB,Funnel: 下一轮漏斗读取新的策略状态
```

这两个 workflow 是独立定时任务，不会自动互相等待。当前错峰设计是“漏斗先产样本，feedback 晚上验收，下一轮漏斗使用结果”。如果手动触发导致重叠，feedback 只处理当时已经落库的数据，漏掉的 observation 会在下一次 feedback 补上。

---

## 2. Secrets（密钥变量）配置

不同 workflow 的必需配置不同，不能把某一组 Secret 说成全局必需：

| 能力 | 配置要求 |
|------|----------|
| AI 研报 / Step4 / 尾盘复判 | 实际选择的 `STEP3_LLM_PROVIDER`、`STEP4_LLM_PROVIDER`、`TAIL_BUY_LLM_PROVIDER` 及 fallback 必须能解析出可用 API key 和 model；部分 provider 有内置默认 model / endpoint，只有无内置 endpoint 的兼容 provider 才需显式 base URL |
| A 股行情 | TickFlow 优先，随后可降级到 Tushare、Akshare、Baostock、Efinance；`TUSHARE_TOKEN` 只是其中一个降级源 |
| 港股 / 美股漏斗与尾盘盘中行情 | 依赖 `TICKFLOW_API_KEY`（以及需要时的 base URL） |
| 云端持久化 / Step4 From Supabase | `SUPABASE_URL`、service role/key、`SUPABASE_USER_ID` 等对应 workflow 注入项 |
| Telegram Step4 通知 | `TG_BOT_TOKEN`、`TG_CHAT_ID` |
| 飞书通知 | `FEISHU_WEBHOOK_URL`；未配置时跳过通知，不应把整个计算任务判为不可运行 |

RAG Actions 当前只把 `RAG_SEMANTIC_PROVIDER` 和 `RAG_SEMANTIC_VETO_ENABLED` 注入环境。所选 provider 必须能从普通 provider 配置解析出可用 API key / model，以及该 provider 所需的 endpoint；`RAG_SEMANTIC_API_KEY` / `MODEL` / `BASE_URL` 是代码支持的显式覆盖项，但 workflow 不会自动把同名 GitHub Secrets 映射进环境，除非先修改 workflow。

注意：Actions 通过 Secrets / Variables 注入环境变量，和本地 `.env` 文件无关。

### Variables（普通配置变量）配置

| Variable（普通配置变量） | 推荐值 | 用途 |
|----------|--------|------|
| `FUNNEL_DYNAMIC_POLICY` | `shadow` | 控制动态策略：`off` 静态、`shadow` 旁路观察、`on` 正式生效。 |

`FUNNEL_DYNAMIC_POLICY` 不是密钥，优先放 GitHub Variables（GitHub 普通配置变量）；workflow（GitHub 自动任务）也兼容同名 Secret（密钥变量）。

---

## 3. 常见故障和排查

### Secret（密钥变量）缺失或过期

**日志特征**：`配置缺失: ...` 或模型调用返回 401

**处理**：去 GitHub → Settings → Secrets 检查对应变量是否存在且有效。

### 数据源超时

**现象**：运行时间比平时长很多

**处理**：A 股日线有自动降级机制（tickflow → tushare → akshare → baostock → efinance），通常自愈。港股 / 美股目前依赖 TickFlow，失败时优先检查 TickFlow key、套餐权限和请求频次。

### tushare IP 超限

**日志特征**：`您的IP数量超限，最大数量为2个！`

**原因**：多个并行 job 同时访问 tushare。

**处理**：确保回测用两阶段架构（Phase 1 单 job 拉数据 → Phase 2 并行格读快照）。不要让多个 job 直接调 tushare。

### 回测快照缺失

**日志特征**：`snapshot missing file: .../hist_full.csv.gz`（快照文件缺失）

**原因**：Phase 1 的 `upload-artifact` 路径和 Phase 2 的 `download-artifact` 路径不一致。

**处理**：检查 workflow yml 里 artifact 的 path 配置。

### Step4 被跳过

**原因**：未配置 `SUPABASE_USER_ID` 或 Telegram 参数，或者本次通过非空 `END_CALENDAR_DAY` 执行历史回放。历史回放会在读取实盘持仓、订单或 Step4 Supabase 状态前强制隔离；这些场景按设计跳过 Step4，不是故障。

回测快照中的行业、市值、概念、热度和财务映射都是当前截面数据。正式回测默认在读取这些文件前关闭它们；只有显式启用 `--use-current-meta` 才会加载，并在报告中按实际来源标记前视偏差。

A 股正式回测固定每日 Top1，与实盘每日最多一个新开仓候选一致。关闭当前截面元数据时没有 point-in-time 行业映射，因此回测不能验证实盘的单行业上限；启用当前行业映射的探索结果必须同时标记前视偏差。

### Signal Feedback 没有更新动态策略

**排查顺序**：

1. 检查 `signal_observations` 是否有最近样本。
2. 检查 `signal_outcomes.status` 是否仍大量为 `pending`。
3. 检查 `signal_health_daily.sample_count` 是否低于阈值。
4. 检查 `signal_registry.status` 是否把信号置为 `EXPERIMENTAL` 或 `RETIRED`。
5. 如果漏斗没有写 `signal_policy_shadow_runs`，确认 `FUNNEL_DYNAMIC_POLICY=shadow` 是否已配置到 GitHub Variables / Secrets。

### 合规简报降级

**现象**：收到的是模板格式的简报而非 AI 生成的

**原因**：合规简报模型未配置 / 模型调用失败 / 输出触发合规校验。降级为本地模板是正常保护行为，不影响主研报。

---

## 4. 运维建议

### 飞书报告呈现

所有通用 Markdown 推送统一经过 `utils/feishu_report_card.py`，自动使用宽屏卡片、语义标题色、摘要面板、分区标题和风险备注。尾盘与回测保留专用富卡片；如果新版通用卡片被飞书拒绝，发送层会自动降级为原始 Markdown 卡片，不影响定时任务通知。

- 改完策略参数后，先手动触发一次 workflow（GitHub 自动任务）做 dry run（试运行）
- 关注 Actions 页面的 Artifacts（运行产物）输出，回测结果会存在那里
- 关键版本变更后，固定 snapshot（快照）跑一轮回测确认效果
