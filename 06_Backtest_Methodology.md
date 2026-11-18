# 回测方法学

回测的目标是验证"策略方向是否有效"，而不是预测实盘收益。本篇解释回测怎么跑、有什么限制。回测指标和偏差术语定义统一见主仓库 [GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md)。

---

## 1. 边界声明

这套回测是**日线级别的方向验证工具**：
- 不模拟盘口深度和撮合排队
- 使用可配置买卖摩擦成本，但不模拟真实盘口深度和排队
- Backtest Grid 当前默认 `pending_mode=only + T+1 open`，与生产候选的跨日 confirmed 和次日开盘口径对齐；尚未在同一 confirmed-only 门槛下证明 `open` 最优，`close` 和 `tail_1455` 仍是研究对照
- 正式回测默认关闭当前截面市值、行业、概念、热度和财务映射；显式启用 `--use-current-meta` 的探索运行才会加载这些前视元数据

---

## 2. 关键参数

| 参数 | 含义 |
|------|------|
| `--start / --end` | 回测时间区间 |
| `--hold-days` | 持有多少个交易日后卖出 |
| `--top-n` | 每日候选上限；0 = 不截断 |
| `--sample-size` | 股票池采样数量（0 = 全量） |
| `--snapshot-dir` | 使用哪个快照目录的数据 |
| `--entry-price-mode` | `open`=T+1 开盘、`close`=T+1 收盘、`tail_1455`=T+1 14:55 分钟价；正式 Grid 当前默认 `open` |
| `--exit-mode` | 离场方式：`close_only`、`sltp` 或 `atr` |
| `--stop-loss` | 止损阈值（如 -7 表示 -7%） |
| `--take-profit` | 止盈阈值（如 18 表示 +18%，0 = 不止盈） |
| `--trailing-stop / --trailing-activate` | 移动止盈回撤和激活门槛，0 = 关闭 |
| `--atr-period / --atr-multiplier / --atr-hard-stop` | `atr` 离场模式的动态止损参数 |
| `--regime-filter` | 兼容旧参数；已废弃，不再改变回测候选 |

---

## 3. 三种离场方式

### close_only（简单持有）

持有 N 天后按收盘价卖出，不做中间干预。适合做策略方向验证。

### sltp（止盈止损）

在持有期内每天检查是否触发止盈或止损：
- 触发了 → 当天按阈值价离场
- 持有期结束都没触发 → 按最后一天收盘价离场

更接近真实操作逻辑。

### atr（动态止损）

按 ATR 周期和倍数生成动态止损，并保留可配置的极限止损地板，用于对齐实盘的波动自适应风控。

---

## 4. 回测网格（GitHub Actions）

当前 Backtest Grid 使用精简的**显式 matrix**，不是以下维度的全笛卡尔积。正式参数网格覆盖近 6 个月、
2020 牛市、2022 熊市、2023 震荡与 2024 高波动五个晋级窗口，并保留固定持有无 SL/TP 基准链路。

| 组合组 | 实际组合 |
|--------|----------|
| 近 6 月 / 2020 牛市 / 2022 熊市基础组 | 持有 10 或 15 天 × 止损 -7% 或 -8%；每个 job 内跑止盈 0% 和 18%，移动止损关闭 |
| 三个中长周期固定持有组 | 持有 5 或 10 天，止损 / 止盈 / 移动止损全部为 0 |
| 近 2 月短窗组 | `h5/sl0/tp0`、`h10/sl0/tp0`、`h10/sl-7/tp0`、`h15/sl-8/tp18`、`h20/sl-8/trailing-5/tp0` |

matrix 的唯一真源是 `.github/workflows/backtest_grid.yml`；修改参数时应同步这里，而不是把各维度误读成全部互相组合。

架构分三阶段：

| 阶段 | 做什么 | 为什么 |
|------|--------|--------|
| Phase 1：fetch | 每个活动周期各拉一次全量行情并生成快照 | 后续策略与参数 job 复用同一周期 artifact |
| Phase 2：grid | 按周期和参数 matrix 并行回测 | 读 artifact 快照，不重复拉行情 |
| Phase 2b：strategy_compare / live_ablation | 仅 `run_strategy_compare=true` 时按分片跑 A/M/P（`amp`）与 I（`calib`）；或通过 `live_ablation_variants`（加 `only:` 前缀可跳过常规网格与基线分片）按单数 `--strategy-variant` 独立跑 `live` 基线消融（如 `only:live,I`） | A/M/P 已完成且未晋级；改变候选或触发规则的变体必须独立重跑全市场信号台账。`notify` 将 `backtest-strategy-*` 单独下载到 `strategy_artifacts/` 与参数格 `artifacts/` 物理隔离，列出不合 `backtest-strategy-<period>-<variant>/` 命名而被忽略的目录，并按 `signal_date+code` 给出相对参照的边际成交 |
| Phase 2c：gate_baseline | 每个活动周期跑 `--execution-regime-gate live` / `off` × `--selection-strategy wyckoff` / `rs` / `random` / `reversal` 八片，退出与组合固定为 15 日 / -8% / +18% / slot_equal_4 | 生产闸门（STEP4 禁买集合 − 豁免）的净效果是 RISK_ON / NEUTRAL 一律禁买，参数格里永远没有牛市主升段的成交样本；off 组用同一快照回答「确认信号本身在被拦掉的水温里赚不赚钱」（#567）。闸门在台账阶段生效，两片各自独立算台账，不复用 grid 台账，也不受 dispatch 的 `execution_regime_gate` 输入影响 |
| Phase 3：notify | 汇总结果推送飞书 | — |

Phase 3 同时产出 `parameter_stability.json` 与 `walk_forward_validation.json`。前者检查最优参数周围是否存在
稳定邻域，锚点和稳定邻居必须完整覆盖 `recent_6m`、`bull_2020`、`bear_2022`、`sideways_2023`、
`volatile_2024`；缺周期只能 `review`。后者按时间顺序在训练窗口选参、下一个窗口原样测试。当前 walk-forward 只覆盖持有期和退出参数，
经典 B/C/D/E 已在 2026-07-18 三周期消融中判定为无效或不稳定，退出默认 matrix，但仍可手动复验。
2026-07-22 的不递补复验进一步否决 F/G/J：移除 EVR、SOS 或加强 Spring 确认都未改善跨周期结果。H
只在牛段有效；K 虽将近期亏损压到 -0.72%，却令牛段降至 -7.67%。参数邻域 0 个稳定，walk-forward
0/8 个测试窗盈利，因此没有任何组晋级生产。主漏斗结构护栏 `S/T/U/V` 与 `Q/R` 同样未通过六周期 `live` 基线及边际成交审计并已移除（见主仓库 Issue `#648`）。

旧 P（CAUTION Spring/SOS 快速退出）只在近六个月有效，也退出默认矩阵。2026-07-25 的 N 组采用“过滤后重排”，
会让 EVR/SOS/LPS 补位，五窗口只有 2/5 改善且相对 M 平均收益下降 3.12pp，故拒绝。随后 O 组验证“禁买后空仓”，
仍只改善 2/5 个窗口、相对 M 平均收益下降 4.95pp，故也拒绝。#85 的 M 虽五窗口均优于 A，但仅一窗口为正且最大回撤 21.22%，
仍不能晋级。run #89 中 P 的五窗口平均现金收益仍为 −0.88%，且在 2023 震荡与 2024 高波动窗口分别
亏损 12.71% 和 10.83%，说明继续缩仓只能减亏，不能证明信号具有正期望。run
[30704303455](https://github.com/YoungCan-Wang/WyckoffTradingAgent/actions/runs/30704303455) 随后固定 P Top-N，
用不补位方式分别禁止 NEUTRAL Spring、LPS、NEUTRAL EVR 和 CAUTION SOS；四组均未晋级。R 虽在 4/5
窗口相对 P 改善且平均增益 +2.82pp，但 P 中直接 LPS 成交仅 8 笔。修复 observation 分页和 tracking
fallback 后，最近推荐事件的成熟 LPS 为 67 条，5 日平均收盘 −2.79%，仍好于全样本 −4.92%；
NEUTRAL × LPS 的 40 条成熟样本为 −1.52%。这不足以证明全局禁用能赚钱，不能据此禁止生产 LPS。
Q/S/T 也跨窗口不稳。

因此 A/M/P 只保留手动复现，默认 Backtest Grid 不再运行策略消融；Q/R/S/T 实验 PR 关闭。报告仍要求
真实 treatment exposure、五窗口全正、最大绝对回撤不超过 20% 和样本外有效，不能凭“相对少亏”晋级。
Layer 2 两轨制（#476）已按此否决：变体 J 只开 `enable_two_track_mode` 与 A 单变量对照，六窗口三胜三负、
均值 +0.52pp 全部来自 recent_6m；J 新增 171 笔成交均收 −2.07%，差于其踢掉的 227 笔 −1.17%；1125 个交易日里
1078 天 L2 放行更少，「提升召回」的前提为反。两轨制函数、`FunnelConfig` 参数与变体 J/L/N 已删除。研究结论
发到 Issue 必须附生产 run 链接，改变候选集合的变体要看边际成交而不只看现金收益差。

Phase 3 还产出 `gate_baseline_report.md/json`，按 `backtest-gate-<period>-<gate>-<strategy>/` 目录配对 live 与 off（无 strategy 后缀的旧目录按 wyckoff 读取），
协议事先固定：每笔 `ret_pct`（已含买卖各 0.5% 摩擦）减去同持有窗口的上证与创业板指涨跌得到两列超额；
均收与超额都给 bootstrap 95% CI；去掉收益最高的 1/3/5 笔后的均收用来暴露右尾依赖；live/off 按
`signal_date+code` 配对，闸门拦掉的「仅 off」成交按水温单列。只有两基准的 CI 都不含 0 且同号才记正/负超额，
六周期里不显著或负超额 ≥ 4 即判该组无跨周期超额。为此回测 `trades_*.csv` 新增 `bench_main_ret_pct` 与
`bench_smallcap_ret_pct` 两列（入场按 T+1 开盘时基准同取开盘，出场取收盘）。
`rs` 片是对照组而非生产逻辑的代理：跳过漏斗，在同一快照上按 60 日涨幅减上证同期涨幅排序，过生产 L1 流动性/价格地板后取 `top_n`，同一代码 `hold_days` 内不重复入选，水温、闸门、入场、退出、摩擦与 wyckoff 片相同。`random` 片在同一流动性地板内按固定种子（`--control-seed`，按种子+日期派生，可复现）随机取 `top_n`，冷却与执行路径同 rs 片，量的是执行路径本身（T+1 开盘入场、-8%/+18% 不对称止损止盈、到期强制离场、摩擦）对任意选股的损耗。报告 `对照组` 一节并列三者的分周期超额，并按合并超额 CI 是否分离（两基准同向）逐个对照判 `wyckoff_below_<control>` / `wyckoff_above_<control>` / `indistinguishable`；单元表附 `止损/止盈/到期` 的 `exit_reason` 分布。判读规则跑前登记（#576）：wyckoff 与 random 重叠即选股层贡献为零、负超额归因执行结构；显著高于 random 才算漏斗有被执行吃掉的选股贡献；显著低于 random 则漏斗在主动挑差股。rs 回答的是「漏斗是否优于朴素排序」，random 回答的是「漏斗是否优于不选」。`reversal` 片是 rs 同一排序取最弱的 `top_n`（短期反转对照，#590）：rs 在 #579 显著低于 random，反转是 A 股最稳的截面效应；判定两步，先对 random 分离，再看自身合并超额 CI 下沿 > 0，只过第一步说明截面信号被换手与止损结构吃掉。

notify 还会用分片的水温序列（`selection_coverage_*.json`）与分片随产物带出的 `benchmark_main.csv` / `benchmark_smallcap.csv` 产出 `regime_timing_report.md/json`（#583）：不选股，只按水温决定持有还是空仓指数，T 日收盘判定、T+1 开盘切换、扣 ETF 佣金万一与滑点，变体 `buy_hold` / `avoid_hard_defense` / `risk_on_only` / `production_gate`。两个基准都满足「六基线周期收益胜持有 ≥ 4 且在场−离场次日均收 CI > 0」记 `timing_value`，只赢回撤记 `drawdown_only`，否则 `no_timing_value`。它回答的是「水温这个部件本身有没有择时价值」。

同一报告还带三个情绪周期变体：每次回测写出 `market_sentiment_<stamp>.csv`（全市场逐日涨停 / 跌停 / 触板 / 炸板 / 最高连板数，生产 `limit_pct` 与触板容差，前复权收盘对前收，创业板 2020-08-24 前按 10%），notify 取净涨停数（涨停 − 跌停）的 250 日分位打状态：< 20% `ice`、< 50% `ebb`、< 80% `warm`、其余 `climax`，不足 120 个观测日不打标签。`sentiment_follow`（warm / climax 在场）、`sentiment_not_ice`、`sentiment_ice_contrarian` 用与水温变体相同的成本与判定规则，报告按水温与情绪状态分别列「状态 → 次日指数收益」条件表。它检验游资口径的「赚钱效应 / 亏钱效应」能否作为指数择时信号。

`exit_baseline` 阶段（#597）把执行结构当被试：7 周期 × `wyckoff` / `random` / `sector_rs`、闸门 off，每片 `--grid-cells` 在同一份信号台账上重放持有期 15 / 30 / 60 日 × {−8% / +18% stop_first, 只到期} 六个单元（台账冷却 = 15 日，grid 阶段同一机制），产物 `backtest-exit-<period>-<strategy>/backtest-exit-h<hold>-sl<stop>-tp<take>-tr0/`。notify 产出 `exit_baseline_report.md/json`：每单元合并逐笔超额 CI、`exit_reason` 分布、组合层超额（现金收益 − 同期指数收益，只有它看得到换手），wyckoff 对 random 的分离状态；整体判定 `positive_structure_found` / `separation_without_positive_excess` / `execution_tax_removable_no_selection_signal` / `execution_tax_persists`。对照组按轮次换，报告按 run 矩阵里实际出现的对照判完整性，每个选股源对 random 单独给 `above_random` / `below_random` / `indistinguishable`。`sector_rs` 是板块动量对照（#599，已结论）：板块内合格票 60 日超额的中位数排板块（合格票 < 5 只不参与），取前 3 板块、板块内按种子随机取 `top_n`。`quality` 是 PIT 质量因子对照（#601）：快照 fetch 阶段用 TickFlow `get_financial_metrics(latest=False)` 写 `financial_history.json`（逐季记录带 `announce_date`，只留回测起点前 400 日以后的记录），信号日只用 `announce_date < 信号日` 且 400 日内的最新一条，取 ROE 高 / 资产负债率低 / 经营现金流÷营收高三项截面百分位均值降序取 `top_n`，三项缺一不参与；它完全不读价格，判定只看 h60 单元。

`leader_baseline` 阶段（#603）是日线能严格表达的「龙头跟随」子集：7 周期 × `random` / `limit_random` / `limit_leader`、闸门 off，`--grid-cells` 1 / 2 / 3 / 5 日只到期（`--grid-prefix backtest-leader`，台账冷却 = 1 日）。候选 = 信号日收盘封涨停的合格票（生产 `core/limit_move.classify_limit_move`，20% 板容差 3%），`limit_random` 按种子随机、`limit_leader` 按连板数（回溯上限 20 日）、成交额排序，两臂每天候选集相同；T+1 开盘入场沿用一字开板顺延规则。报告由同一构建器 `--spec leader` 产出 `leader_baseline_report.md/json`：`limit_random` 对 `random` 分离答涨停本身有无次日信息，`limit_leader` 对 `limit_random` 分离答排序有无增量。
触发器阈值由独立的 `backtest_trigger_calibration.yml` 标定：每周期先抓一次快照，再按“周期 × 单阈值值”并行重跑，避免单个 job 串行网格超过 6 小时。报告必须收齐每个周期和阈值的矩阵产物，才能解释 SOS/Spring/LPS 的样本外结论。周期与 Backtest Grid 一致（含 `bull_2025`），calibrate job 注入同一份 `STEP4_BUY_*` 闸门 env，否则 `live` 闸门会回退到硬编码集合、在标定里放行 RISK_ON / NEUTRAL，与生产方向相反。

回放阶段会在每个历史区间开始时预计算各股票在全部交易日的历史终点位置，日循环按整数位置切片，并复用
“日期已排序”标记，避免逐日逐股重复搜索和单调性扫描。它只优化行情访问路径，不改变信号、成交或退出口径。

正式 Grid 固定每日 Top1，确认口径默认 `pending_mode=only`。生产基线仍按最佳确认分数降序、代码升序稳定
排序；历史消融的仓位与条件过滤没有进入生产。pending 池始终照常推进确认与过期；
`both` 和 `off` 只用于研究确认门槛的影响。confirmed-only 成交标签必须显示实际确认信号族，不能因
同日更高的裸形态分数退化为未确认标签。

---

## 5. 大盘水温仓位控制口径

`--regime-filter` 过去会在回测里按大盘状态裁剪开仓数量，但这会造成一个问题：回测候选比实盘漏斗更少，调参结论不可信。

当前版本中，`--regime-filter` 只作为兼容旧脚本的参数保留，**不再生效**。回测候选口径跟随实盘漏斗：市场水温仍参与漏斗配额、loss guard、候选解释和执行闸门，但不再额外套一层回测专用仓位裁剪。

具体水温定义和实盘执行含义见 [板块轮动与大盘水温](04_Finance_Sector_Rotation_Regime)。

| 水温 | 回测处理 | 实盘含义 |
|------|----------|----------|
| NEUTRAL | 跟随漏斗候选 | 正常选股 |
| RISK_ON | 跟随漏斗候选 | 保留 AI/shadow 研究对照，生产执行禁止新开仓 |
| PANIC_REPAIR / BEAR_REBOUND | 跟随漏斗候选 | 允许少量复核，禁止自动开仓 |
| PANIC_REPAIR_CONFIRMED | 跟随漏斗候选 | 最多一只小额 PROBE，禁止 ATTACK |
| RISK_OFF / CRASH | 跟随漏斗候选 | 实盘执行闸门默认禁止新仓，只影子观察 |

这样做的目的不是忽略大盘，而是避免“回测独有规则”污染实盘策略评估。

---

## 6. 已知偏差（必读）

### 前视偏差

正式回测在读取快照元数据前关闭当前截面市值、行业、概念、热度和财务过滤。只有显式传入 `--use-current-meta` 的探索性运行会加载当前截面元数据，并必须在 summary 中披露；这类结果不得用于生产晋级。

### 幸存者偏差

股票池不包含已退市公司，历史样本的安全性会被高估。

**结论**：回测结果适合做"参数方向验证"，不适合做"实盘收益承诺"。

---

## 7. 对比实验的规则

要对比两次回测结果，必须确保以下条件相同：

- 同一份快照数据
- 同一种 exit_mode
- 同一种 entry_price_mode
- 同一个 top_n 和 sample_size
- 每次只改一个变量
- 保留变更日期、数据源、代码版本和关键参数

否则结果不可比。你对比的不是策略差异，而是口径差异。

### 趋势延续回撤门槛消融（2026-08-13）

对 997 只分层抽样 A 股、约 147 万根日 K 和 28,578 个可执行事件比较 `MDD60 < 20%` 放行组、
`MDD60 >= 20%` 拦截组及无门槛组。次日开盘入场，剔除高开超过 4% 与一字日，扣除 0.15% 摩擦成本。
取消门槛相对保留门槛的按日等权 T+5 差为 +0.058 个百分点，95% 置信区间跨 0，未证明方向收益提升；
但 5 日 MFE 增加约 0.58 个百分点、MAE 恶化约 0.38 个百分点。结论是该指标衡量波动而非方向，
因此生产中改为风险标签、排序轻度降权与 ATTACK 降级 PROBE，不再一票否决。

---

## 8. 命令示例

```bash
# 止盈止损口径
python -m scripts.backtest_runner \
  --start 2025-10-01 --end 2026-04-03 \
  --hold-days 30 --top-n 3 --board all --sample-size 0 \
  --snapshot-dir data/funnel_snapshots/full_fetch_20260403 \
  --exit-mode sltp --stop-loss -7 --take-profit 0 --sltp-priority stop_first

# 简单持有口径（历史对照）
python -m scripts.backtest_runner \
  --start 2025-10-01 --end 2026-04-03 \
  --hold-days 30 --top-n 3 --board all --sample-size 0 \
  --snapshot-dir data/funnel_snapshots/full_fetch_20260403 \
  --exit-mode close_only
```
