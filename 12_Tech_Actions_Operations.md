# GitHub Actions 运维

本篇只负责“任务为什么没跑、失败后怎么查、能否安全补跑”。完整 workflow 清单、北京时间和入口脚本不在
Wiki 复制维护：唯一真源是 `.github/workflows/`，可读总表见主仓库
[ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md#github-actions-主要工作流)。

## 1. 先确认真实运行状态

### 独立午间研究行情传输

本地12:00午间研究使用 TickFlow GET `/v1/quotes?universes=CN_Equity_A` 整池快照后本地筛选；补持仓与指数分别批量请求，`symbols` 为逗号分隔查询参数，不使用 POST JSON。历史日K默认且最多100只一批，184只拆100+84；分钟线使用专门的批量接口，其上限独立。禁止全池失败后逐股轮询；同轮复用核验过的上午快照，不跨日或混入午后。接口成功不是尽调成功，仍需记录覆盖缺口并守住不可执行门槛。本节不改变生产策略信号定义。

独立午间研究以本次直接查询的线上 `USER_LIVE:<user_id>` 原表值为准。持仓、股数、成本、止损、现金及 state signature 的正常变化，以及 `updated_at` 未同步、滞后或缺失，仅作非阻断审计提示，不要求与历史一致，也不因此中止研究。必要时复查一次并采用最后成功读取的当前值。只有身份/项目不匹配、查询失败、组合缺失或必需数值不可用时，局部停用受影响的持仓动作计算；独立市场与消息研究继续。此规则不授权修改账户或放宽行情、原文尽调门槛。

```bash
# 查看工作流和最近运行
gh workflow list
gh run list --limit 20

# 查看失败步骤；下载报告或日志 artifact
gh run view <run-id> --log-failed
gh run download <run-id> --dir /tmp/wyckoff-run
```

排查时区分三种状态：

- `queued / in_progress`：任务仍在运行，不能提前判失败。
- `completed / success`：步骤和 artifact 生成完成，不代表策略证据通过。
- `completed / failure`：先看失败 job，再判断是配置、数据源、代码还是 artifact 契约问题。

核心日常工作流（`premarket_risk`、`sector_continuity`、`wyckoff_funnel_hk`、`wyckoff_funnel`、`recommendation_tracking_reprice`、`signal_feedback`、`wyckoff_funnel_us`）均已停用晚点高达 20+ 小时的 GitHub `on: schedule`，统一由 Cloudflare Worker（`wyckoff-api` `scheduled()`，配置于 `web/apps/api/wrangler.toml` `[triggers]`）准点调用 GitHub REST API `workflow_dispatch` 秒级发车；没有 `schedule` 事件记录属于正常现象（排查时看 `event=workflow_dispatch` 与 Cloudflare Worker Cron Events）。
评估类工作流（`regime_forward_eval`、`factor_ic_eval`、`exit_attribution` 等）及私人实盘 `nav_snapshot` / 实验 `t4_shadow` 已暂停自动定时，保留手动补跑入口。

排查 Web 部署问题时先看 `Web deployment health`：它在 `main` 的 CI 成功后自动从 GitHub runner 轮询
Worker `/api/health` 和 Pages `/chat`，也可手动触发；它失败说明生产部署不可达，而不是策略任务出错。

## 2. 任务之间的运维关系

| 关系 | 运维含义 |
|------|----------|
| 盘前风险 → Step4 / 次日执行 | 状态缺失或过期按 fail-closed 禁新仓，不能用另一个 `NORMAL` 覆盖 |
| 盘前动作 → OMS | 只使用 `EXIT / TRIM / HOLD / PROBE / ATTACK`；`CAUTION` 仅开放 PROBE，硬拦截状态只管理旧仓 |
| 漏斗 → Signal Feedback | 漏斗先写 observation，feedback 晚些验收；只结算缺失/`pending` horizon，同股共享一次行情拉取 |
| 因子 IC 评估 → IC 影子池 | 按需手动扫描只评估不下单；日频影子池用同窗口连续因子排序写 observation，不进推荐/OMS，也不进 health/registry |
| A 股漏斗 → 强势股复盘 | 漏斗上传不含 K 线的逐股 as-run trace；Review 按前一交易日精确下载，输出结构化 JSON/Markdown，并展示逐层、跟踪、AI、开盘及盘中可交易状态；影子车道只观察、不写库 |
| Signal Feedback → Reflection | Worker 周五派发传入 `run_weekly_reflection=true`（周一至周四传入 `false`），在同一 workflow 续跑 shadow 反思；手动触发默认 `auto` 立即补跑 |
| 美股漏斗 → 推荐表现 | 美股收盘后同一 workflow 先写推荐、再刷新表现，不另起重复 runner |
| Fetch snapshot → Backtest Grid | grid 只读 artifact；快照缺失时不要让每个并行 job 重新拉数据 |
| Backtest Grid → 策略治理 | 结构化确认、稳定性和 walk-forward 是晋级证据；Actions 绿色不是 `pass` |
| Backtest Grid → 策略消融 | A/M/P 默认不复跑；`run_strategy_compare=true` 时额外启动 `amp`/`calib` 分片；`live_ablation_variants` 按需启动基于 `live` 的独立台账消融 `live_ablation` 分片（加 `only:` 前缀仅跑消融、跳过 `grid` 与基线矩阵，最长周期优先调度）。单变体分片产物必须落在 `backtest-strategy-<period>-<variant>/` 子目录，`notify` 统一将其下载至独立的 `strategy_artifacts/` 汇总（与 `artifacts/` 物理隔离），不合命名的目录会在报表里列为已忽略 |
| Backtest Grid → 闸门基线 | `gate_baseline` 每个活动周期固定跑 live/off × wyckoff/rs/random/reversal 八片（各自独立算台账，48 个 job、并行度 12；wyckoff 片 bull_2025 约 2 小时，rs / random / reversal 片不跑漏斗、约 15 分钟），产物 `backtest-gate-<period>-<gate>-<strategy>-<run>` 在 notify 里下载到独立的 `gate_artifacts/`，不能混进 `artifacts/`——市场报告与飞书卡片按日期区间兜底归周期，off 组混入会被当成参数格单元计入「最佳参数」；汇总缺格只标 `incomplete`，不阻断飞书卡片；分片会把快照里的 `benchmark_main.csv` / `benchmark_smallcap.csv` 一起带进产物，notify 据此产出 `regime_timing_report.md/json`（水温纯择时基线，#583）；分片的 `market_sentiment_<stamp>.csv` 同时进产物，供同一报告的情绪周期变体使用；`exit_baseline` 另跑 7 周期 × wyckoff/random/一组轮换对照（当前 quality，#601；读快照 `financial_history.json`）21 片（并行度 7，闸门 off，六个退出单元共用台账），产物 `backtest-exit-<period>-<strategy>-<run>` 下载到独立的 `exit_artifacts/`，notify 产出 `exit_baseline_report.md/json`（#597）；`leader_baseline` 再跑 7 周期 × random/limit_random/limit_leader 21 片（并行度 7，闸门 off，1/2/3/5 日只到期共用台账），产物 `backtest-leader-<period>-<strategy>-<run>` 下载到 `leader_artifacts/`，notify 用 `--spec leader` 产出 `leader_baseline_report.md/json`（#603） |
| 触发权重 → 触发分值 | 同一 workflow 的两个 job 用 `needs` 串起来，两者共用同一份 90 分钟的触发面板缓存；面板缓存只精确命中本轮，不留兜底，取不到直接失败 |
| Maintenance → 滑动窗口表 / 影子充值 | 默认清理到期数据（不补跑上游）；手动传入 `shadow_topup_amount` + `shadow_topup_id` 时仅执行影子账户幂等现金充值 |

手动触发漏斗和 feedback 重叠时，feedback 只处理当时已落库的数据；遗漏 observation 会在下一次运行补上。
A 股阶段顺序见主仓库
[A_SHARE_FUNNEL_FLOW.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/A_SHARE_FUNNEL_FLOW.md)。

**cron 间隔不构成执行顺序。** 公开仓实测 GitHub `on: schedule` 派发比 cron 时间晚 3~22 小时且顺序不可控，故核心日常作业已迁至准点的 Cloudflare Worker Cron Trigger 派发 `workflow_dispatch`。但即便准点派发，若 B 强依赖同一批次 A 的运行产物，仍应优先放进同一个 workflow 用 `needs` 串联。判别方法：读上游生产漏斗的 `daily-job-artifacts-*` 是安全的（90 天历史窗口、取不到就整节跳过），读同一批次里兄弟任务刚产出的东西才需要 `needs` 保证。

## 3. Secrets 与 Variables

不要维护一份“所有任务都必需”的密钥清单。按失败 workflow 的 `env` 和所选 provider 检查：

| 能力 | 配置类别 |
|------|----------|
| Cloudflare Worker 准点派发 Actions | Worker Secret `GH_ACTIONS_DISPATCH_TOKEN`（仅授予本仓 `Actions: Read and write` 的 Fine-grained PAT；未配置时记录 `workflow_scheduler.missing_token` 且不重试）；可选暂停开关 `GH_WORKFLOW_SCHEDULER_DISABLED=true` |
| AI 研报、Step4、持仓诊断 | 对应 provider 的 API key、model；无默认 endpoint 时再配 base URL |
| A/H/US 行情 | 对应市场启用的数据源 key 与套餐权限 |
| 持仓总权益折算 | 默认使用 ECB 参考汇率；若券商口径不同，配置 `PORTFOLIO_HKD_CNY_RATE` / `PORTFOLIO_USD_CNY_RATE` |
| 云端写入 | Supabase URL、service role 和需要时的 user ID |
| Telegram / 飞书 | 对应 bot、chat 或 webhook；Step4 缺少 Telegram 通道会跳过，落库后推送失败会保留工单并显式失败 |

`FUNNEL_DYNAMIC_POLICY` 是普通 Variable，优先配置在 GitHub Variables；`off / shadow / on` 的业务语义见
主仓库 [SIGNAL_FEEDBACK_LOOP.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/SIGNAL_FEEDBACK_LOOP.md)。
Actions 使用 Secrets / Variables 注入环境，与开发者本地 `.env` 无关。

## 4. 常见故障

### 配置缺失、401 或模型不可用

确认失败步骤实际选择的 provider，再检查对应 key、model 和 endpoint。不要因为另一个 provider 的 key 存在
就判断配置完整；fallback 也必须有可解析的凭据。

### 行情超时或限流

- A 股先确认本轮实际命中了哪个数据源以及是否发生降级。
- 港股、美股优先检查 TickFlow key、套餐权限、频率和 symbol 格式。
- 出现 Tushare IP 超限时，确认回测仍采用单 fetch job + artifact + 并行 grid，不能让 matrix 各自拉数据。

### 回测快照缺失

日志通常包含 `snapshot missing file`。比较 fetch 的 `upload-artifact` 路径与 grid 的 `download-artifact`
路径、artifact 名和周期 key；不要用临时网络重拉掩盖快照契约错误。

### 强势股复盘找不到生产 trace

先确认前一交易日对应的成功 `Wyckoff Funnel` run 中存在
`artifacts/review_trace_YYYYMMDD.json.gz`，再检查 artifact 是否过期、目标日期是否为真实前一交易日以及
Review 是否具备 `actions: read`。定时任务不会静默启动完整全市场回放；需要临时补跑时手动触发并显式勾选
`allow_full_funnel_fallback`。trace 只占用既有 GitHub Actions artifact，不写新 Supabase 表。

### Step4 被跳过

依次检查：

1. 生产 `wyckoff_funnel.yml` 已默认设置 `DAILY_JOB_SKIP_STEP4=1` 关闭私人实盘持仓诊断与 AI 再平衡/卖点工单（需恢复时置 `vars.DAILY_JOB_SKIP_STEP4=0`，或单次使用 `step4_from_supabase.yml`）。
2. 本次是否设置了历史 `END_CALENDAR_DAY`；历史回放按设计隔离持仓和订单。
3. Supabase user ID、账户状态和通知配置是否满足该 workflow 入口。
4. 市场信号是否缺失、过期或仍是盘前单边数据。
5. 候选是否完成跨日确认、数据质量和市场闸门。

默认开关关闭与历史回放跳过 Step4 都是设计边界，不是故障。

持仓结构退出只看本仓 `buy_dt` 之后的路径；缺日期会 fail-closed。录入新仓必须写合法建仓日，禁止用 `update` 或成交回填在空账本补出无日期持仓，否则倒挂止损护栏会被跳过、诊断会把建仓前破位当成当前仓的 EXIT。

### Step4 已落库但 Telegram 推送失败

不要直接重跑 Step4。`trade_orders` 是 OMS 幂等事实源，Telegram 超时可能实际已经送达；系统会保留本轮工单并让任务失败，避免重跑 LLM/OMS 产生重复或冲突指令。先从 Supabase 核对本轮 `run_id` 与工单正文，再单独处理通知。只有订单写入后的数据库持久化失败才会按本轮 `run_id` 精确作废新工单；回滚失败会作为独立错误暴露。

### Signal Feedback 没有更新动态策略

先分清是“跑完了但没更新”还是“整轮直接失败”。后者表现为 `failed to load signal outcomes`，
下面这些检查一条都用不上：根因在分页拉取，单页一个 504 就会掀掉整轮。已按 `TICKFLOW_*` 同样的口径
加了重试，`SIGNAL_FEEDBACK_MAX_RETRIES` 默认 3、`SIGNAL_FEEDBACK_RETRY_BACKOFF_SECONDS` 默认 1；
若仍反复失败，是 Supabase 侧持续不可用，不要靠调大重试次数硬扛。

跑完了但没更新，按顺序检查：

1. `signal_observations` 是否有新样本；
2. `signal_outcomes.status` 是否仍为 `pending`；
3. health 的成熟样本是否达到阈值；
4. registry 是否处于 `EXPERIMENTAL / RETIRED`；
5. Shadow 模式是否真的写出 `signal_policy_shadow_runs`；
6. 归因报告是否过期，正式 gate 是否仍被回测或人工复核阻断。
7. 单票动态影子晋级还要检查 `FUNNEL_DYNAMIC_SHADOW_PROMOTION`、对应 regime 的 5 日 health 样本、起跳板结构和风险 blocker；晋级成功也只会增加 Step3 复核席位。

已经是 `done` 的 horizon 不会重复写入或重拉行情；日志中的 `unsettled` 为零通常表示没有待结算数据，
不是任务失效。策略反思只在周五定时运行或手动触发时执行。

字段含义和展示优先级只在主仓库反馈文档维护，Wiki 不再复制。

### 报告降级或样式变化

通用 Markdown 推送经过 `utils/feishu_report_card.py`，卡片被拒绝时会回退原始 Markdown。先区分“计算失败”
和“通知降级”；持仓诊断、回测等专用卡片不应因通用样式调整而改变策略结果。

## 5. 安全补跑清单

1. 确认目标日期、市场和交易日状态。
2. 查看 workflow 的 concurrency group，避免与实盘 OMS 或同分支回测互相取消。
3. 对写库、回刷和策略变更先使用 dry-run / Shadow。
4. 下载并核对 artifact，而不是只看 Actions 绿色勾。
5. 回测同时检查跨周期确认、参数稳定性和 walk-forward。
6. 修复根因后再补跑；不要用手动结果覆盖原失败证据。
7. 历史回刷必须具备完整市值、沪指/小盘双基准和零失败行情批次；任一关键源降级时中止，不得覆盖生产数据。
