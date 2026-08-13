# GitHub Actions 运维

本篇只负责“任务为什么没跑、失败后怎么查、能否安全补跑”。完整 workflow 清单、北京时间和入口脚本不在
Wiki 复制维护：唯一真源是 `.github/workflows/`，可读总表见主仓库
[ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md#github-actions-主要工作流)。

## 1. 先确认真实运行状态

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

盘前风险由 Codex Automation 调用 `workflow_dispatch`，不是 GitHub cron；没有 schedule 记录不等于未配置。
所有定时 workflow 也可手动补跑，但补跑前要确认交易日、目标日期和并发组。

排查 Web 部署问题时先看 `Web deployment health`：它在 `main` 的 CI 成功后自动从 GitHub runner 轮询
Worker `/api/health` 和 Pages `/chat`，也可手动触发；它失败说明生产部署不可达，而不是策略任务出错。

## 2. 任务之间的运维关系

| 关系 | 运维含义 |
|------|----------|
| 盘前风险 → Step4 / 次日执行 | 状态缺失或过期按 fail-closed 禁新仓，不能用另一个 `NORMAL` 覆盖 |
| 盘前动作 → OMS | 只使用 `EXIT / TRIM / HOLD / PROBE / ATTACK`；`CAUTION` 仅开放 PROBE，硬拦截状态只管理旧仓 |
| 漏斗 → Signal Feedback | 漏斗先写 observation，feedback 晚些验收；只结算缺失/`pending` horizon，同股共享一次行情拉取 |
| A 股漏斗 → 强势股复盘 | 漏斗上传不含 K 线的逐股 as-run trace；Review 按前一交易日精确下载，输出结构化 JSON/Markdown，并展示逐层、跟踪、AI、开盘及盘中可交易状态；影子车道只观察、不写库 |
| Signal Feedback → Reflection | 周五归因完成后在同一 workflow 续跑 shadow 反思；手动触发可立即补跑 |
| 美股漏斗 → 推荐表现 | 美股收盘后同一 workflow 先写推荐、再刷新表现，不另起重复 runner |
| Fetch snapshot → Backtest Grid | grid 只读 artifact；快照缺失时不要让每个并行 job 重新拉数据 |
| Backtest Grid → 策略治理 | 结构化确认、稳定性和 walk-forward 是晋级证据；Actions 绿色不是 `pass` |
| Backtest Grid → 历史消融 | A/M/P 默认不复跑；只有显式 `run_strategy_compare=true` 才额外启动五个全市场任务 |
| Maintenance → 滑动窗口表 | 只清理到期数据，不负责补跑失败的上游任务 |

手动触发漏斗和 feedback 重叠时，feedback 只处理当时已落库的数据；遗漏 observation 会在下一次运行补上。
A 股阶段顺序见主仓库
[A_SHARE_FUNNEL_FLOW.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/A_SHARE_FUNNEL_FLOW.md)。

## 3. Secrets 与 Variables

不要维护一份“所有任务都必需”的密钥清单。按失败 workflow 的 `env` 和所选 provider 检查：

| 能力 | 配置类别 |
|------|----------|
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

1. 本次是否设置了历史 `END_CALENDAR_DAY`；历史回放按设计隔离持仓和订单。
2. Supabase user ID、账户状态和通知配置是否满足该 workflow 入口。
3. 市场信号是否缺失、过期或仍是盘前单边数据。
4. 候选是否完成跨日确认、数据质量和市场闸门。

历史回放跳过 Step4 通常是安全边界，不是需要强行绕过的故障。

持仓结构退出只看本仓 `buy_dt` 之后的路径；缺日期会 fail-closed。录入新仓必须写合法建仓日，禁止用 `update` 或成交回填在空账本补出无日期持仓，否则倒挂止损护栏会被跳过、诊断会把建仓前破位当成当前仓的 EXIT。

### Step4 已落库但 Telegram 推送失败

不要直接重跑 Step4。`trade_orders` 是 OMS 幂等事实源，Telegram 超时可能实际已经送达；系统会保留本轮工单并让任务失败，避免重跑 LLM/OMS 产生重复或冲突指令。先从 Supabase 核对本轮 `run_id` 与工单正文，再单独处理通知。只有订单写入后的数据库持久化失败才会按本轮 `run_id` 精确作废新工单；回滚失败会作为独立错误暴露。

### Signal Feedback 没有更新动态策略

按顺序检查：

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
