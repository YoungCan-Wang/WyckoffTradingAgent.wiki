# 板块轮动与大盘水温

A 股最显著的特征之一：**板块一日游**。今天涨停的行业明天就哑火，资金一天一换。

本篇记录系统如何应对这种快速轮动，以及大盘水温仓位控制的实证依据。板块、水温、watch_score、mainline_score 等术语定义见主仓库 [GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md)，这里重点讲系统为什么这样调参。

---

## 1. 板块轮动有多快

实测数据（2025-10 至 2026-04，申万一级 31 个行业）：

| 指标 | 数值 | 大白话 |
|------|------|--------|
| Top3 板块次日重合率 | 14.8% | 今天的热门板块，明天 85% 概率换了 |
| Top3 完全不同的天数 | 63.2% | 近 2/3 的日子，热门板块全部换人 |
| 板块领涨只持续 1 天 | 46.6% | 近一半的"领涨"只有一天寿命 |

**结论**：任何依赖"板块会延续领涨"的策略在 A 股会严重失效。

---

## 2. 系统怎么应对

### 降低板块延续依赖

- `hot_bonus`（热门板块加分）从 0.05 降至 0.02
- 新增 3 日动量因子 q3，快速感知方向变化
- 板块强度公式从 `0.7×q20 + 0.3×q5` 改为 `0.4×q20 + 0.3×q5 + 0.3×q3`
- 板块连续性报告写入概念热度历史，供主线引擎判断“延续主线”还是“一日游”

### 简化 Layer 3 行业共振（Top 5 行业纯单标签）

旧版 L3 采用 11 个参数的多标签概念模式与复杂分位数过滤，全市场 6 年实测扣费后净均值为 **-0.027%**，存在严重过拟合。
新版（PR #454 / #473）全面收敛为**极简 Top 5 行业单标签共振**：
- 按候选数量筛选 Top 5 热门行业（`top_n_sectors: 5`），若入选总数少于 3 只则降级全量通过，避免冷清行情空仓。
- 彻底移除旧版 7 个分位数及强度阈值参数（`sector_min_count`, `sector_count_quantile`, `sector_super_strength_quantile` 等）。
- 实测全市场 5,510 只股票（2021-2026）22.7 万笔交易，扣费后净均值达 **+0.235%**（$t=15.57$），较旧版净提升 **+0.262pp**。

### 增加主线发现，而不是追热点

旧版 L3 容易把板块理解成“今天涨得多的行业”。新版把它拆成两件事：

| 模块 | 解决的问题 |
|------|------------|
| `sector_rotation` | 今日市场状态和板块水温，用来调仓位和惩罚高潮/派发 |
| `theme_radar` | 中长线主题雷达，用概念热度历史和候选强度识别持续主线 |
| `rotation_watch` | 主题雷达中的短周期 Shadow：用 5/10/20 日相对动量、5 日上涨宽度和热度识别正在升温的主题，只做报告提示 |
| `cluster_watch` | 主题雷达中的抱团共振 Shadow：统计主题内 200 日 `MA50 > MA200` 多头占比与当日放量起跳股票数/占比，仅作报告与二次分析提示，不改正式候选加减分 |
| `policy_discovery / squeeze_watch` | DeepSeek 实时政策解构引擎（`integrations/policy_discovery.py`，`FUNNEL_POLICY_DISCOVERY_ENABLED` 默认关闭底层注入）：经白名单与词长校验后产出 `dynamic_aliases`、`boost_themes` 与 `squeeze_themes`（独立展示于 `capital_migration.squeeze`） |
| `mainline_engine` | 把主题内核心票放入候选池，再用 timing gate 判断是否可买 |

因此，主线票不是因为“概念热”就买，而是先进入视野，再等待回踩 MA20、平台再突破或缩量强承接。
短周期轮动也不能替代中长线主题确认：它不会打开市场总闸，不会写入正式推荐，也不会改变 OMS。英文主题缩写只按独立词边界匹配，避免把 `MicroLED` 中的 `CRO` 误识别成创新药。

---

## 3. 板块状态分类

系统每天根据各行业涨跌分布，判定当前属于哪种板块状态：

| 状态 | 特征 | 系统反应 |
|------|------|---------|
| 共识高潮 | 多板块同时暴涨，市场亢奋 | 重扣（-0.15），警惕见顶 |
| 分歧回调 | 涨跌严重分化，领涨板块回调 | 微加分（+0.01） |
| 健康主线 | 一条明确主线持续领涨 | 加分（+0.03） |
| 派发风险 | 领涨板块高位放量滞涨 | 重扣（-0.10），最危险状态 |
| 中性混沌 | 涨跌互现，无序 | 不加不减 |

实测验证：共识高潮后 3 日下跌 > 2% 的概率达 29.8%，所以扣分有据可依。

---

## 4. 大盘水温与执行闸门

**核心结论：选股选得好，不如市场选得对。**

先用指数相对 MA50/MA200 和 MA50 斜率输出 BULL / TRANSITION / BEAR 结构周期，再叠加市场广度判定短期水温。趋势结构的 RISK_ON 未获中期广度确认时回落 NEUTRAL，不再转为 CAUTION 试探；中期广度确认后当日广度转弱才进入 CAUTION。结构 BEAR 即使近 3 日反弹也保持 RISK_OFF；只有全市场广度真正转强才降为 BEAR_REBOUND 观察。结构路由（多头回踩与多头恐慌修复转 CAUTION，右侧站回 MA50 转 BEAR_REBOUND，过渡区破 MA50 转 NEUTRAL）目前只输出影子标签 `regime_route_shadow`，写入日志和影子账本计划的 `route:<rule>`，不改变水温与买入。在 BEAR_REBOUND / CAUTION 下屏蔽 `trend_breakout` 买点（车道层不产出，Step4、影子账本与回放按执行日水温拦截）。当前系统不再用一个回测专用 `--regime-filter` 直接裁剪开仓数量，而是让水温进入三处实盘链路：

- 漏斗 AI 入口：生产按形态质量统一竞争，Trend / Accum 配额仅保留为动态策略 shadow 对照
- loss guard：弱市、修复市、过热市会拦截低质量追涨
- 执行闸门：跨日 confirmed 和 OMS 决定是否允许真正开仓

| 水温 | 含义 | 系统动作 |
|------|------|---------|
| NEUTRAL | 均线健康，正常市况（震荡轮动期） | 默认 `mainline_active`；生产纳入 `STEP4_BUY_BLOCK_REGIMES` 时降为 `execution_blocked`：保留 AI/shadow 对照，禁止正式推荐与新开仓，提示严禁追新、已有持仓严守既有止损、不加仓（依据是该档正式推荐绝对收益为负；主动减仓在持仓口径上未量过，不写） |
| RISK_ON | 短线过热 | `overheat_shadow`：保留 AI/shadow 研究，禁止正式推荐和新开仓 |
| PANIC_REPAIR / BEAR_REBOUND | 暴跌后修复候选，方向未确认 | `repair_review`：允许少量复核，但不写正式推荐、不新开仓 |
| PANIC_REPAIR_CONFIRMED | 修复候选次日通过指数价格与全市场广度确认 | `repair_probe`：最多一只、单票不超过总资产5%的 PROBE；禁止 ATTACK、追价和自动扩仓 |
| CAUTION | 情绪扰动、需要确认 | `confirmation_only`：只允许二次确认后的 PROBE，最多一只小仓位，禁止 ATTACK |
| RISK_OFF | 均线空头排列，趋势向下 | 仅影子观察，不送 AI，不新开仓 |
| CRASH / BLACK_SWAN | 广度断崖或盘前极端风险 | 全局禁止普通新仓，只影子观察（`CRASH` 呈恐慌底特征，严禁追新但已有持仓未触止损切莫盲目割肉） |
| UNKNOWN | benchmark 或盘前关键数据缺失 | fail-closed：只管理旧仓，数据恢复前禁止新开仓 |

恐慌修复采用三日状态机：恐慌日为 `CRASH`；次日指数达到反弹阈值、上涨家数占比不低于60%且涨跌幅中位数为正，才进入 `PANIC_REPAIR`；再下一交易日指数收益不低于0%、上涨家数占比不低于50%且中位数不为负，才进入 `PANIC_REPAIR_CONFIRMED`。普通 `RISK_OFF` 的单日普涨不会直接升级为修复成立。

候选执行还限制未确认 Alpha `launchpad`：CAUTION 下只保留影子观察，其它可交易水温最多占一个候选席位，先为 Spring/LPS/SOS、主线和其它确认结构保留空间。

抗跌观察车道（crash_resilience_watch）及其驱动的 `CRASH_LEFT_PROBE` 左侧试探仓位权限已于大样本回测证明系统性负期望（T+5 均收 -1.76%，胜率 31%），下线：CRASH 下不再产生任何左侧试探权限，仅保留影子观察。

盘前动作和 OMS 共用 `EXIT / TRIM / HOLD / PROBE / ATTACK` 五种真实动作。报告不再展示无法进入决策解析器的 `LIGHT_ADD / FULL_ATTACK`；已有浮盈仓的加仓通过 `ATTACK + is_add_on` 执行，亏损补仓会降级为 HOLD。局部信号的历史胜率只进入 shadow 研究，不得绕过 RISK_ON、CRASH 等全局新仓闸门。

### 实测验证（2025-10 至 2026-04）

| 水温 | 平均收益 |
|------|---------|
| NEUTRAL | **+1.17%** |
| RISK_ON | **-1.54%** |
| CRASH | **-3.2%** |

中性市场是唯一正收益的环境。过热追高和崩盘抄底都亏钱。

### 大盘门控与方案 A 前瞻影子跟踪

为解决大盘择时“回测过度拟合、样本外失灵”的问题（#452/#462/#470/#471）：
- **方案 A 影子跟踪（Forward Shadow Mode）**：每日日常漏斗并行以中证全指（`000985`）评估 MA20 + 1% 缓冲 hurdle 的 `ALLOW`/`BLOCK` 裁决，结果打标写入 `strategy_signals` 表与研报的 `market_regime_shadow`。
- **生产零阻断**：生产环境总门控保持 `enable_market_regime_gate=False`（零干扰、零阻断），在不伤害实盘与影子账户的前提下，积累真正无偏的前瞻实盘样本。
- **离线回测消融**：在回测框架中通过策略变体（如 Variant R/N；Variant Q 已被 #467 否决）对照门控效果，必须满足跨全周期一致跑赢且扣费后为正才可申请晋级。

---

## 5. watch_score 评分公式

传统 Wyckoff 候选会计算 `watch_score`，排序后取 Top-N：

```
watch_score = 0.25×q20 + 0.20×q5 + 0.05×q3
            + 0.20×dry_q + 0.30×trigger_q
            + hot_bonus + sector_bonus - extension_penalty
```

| 因子 | 含义 | 权重 |
|------|------|------|
| q20 | 20 日动量排名 | 0.25 |
| q5 | 5 日动量排名 | 0.20 |
| q3 | 3 日动量排名（新增） | 0.05 |
| dry_q | 缩量程度排名 | 0.20 |
| trigger_q | 威科夫信号质量排名 | **0.30**（第一权重） |
| hot_bonus | 热门板块加分 | 0.02 |
| sector_bonus | 板块状态修正 | -0.15 至 +0.03 |
| extension_penalty | 20 日 / 5 日涨幅过度延展惩罚 | 最高 0.40 |

威科夫信号质量（trigger_q）是最大权重，这符合传统候选“以量价结构为核心”的定位。`extension_penalty` 会对 20 日涨幅超过 45% 或 5 日涨幅超过 18% 的加速延展逐步扣分，避免排序追高。主线候选另算 `mainline_score = 0.30×theme_score + 0.25×stock_role_score + 0.20×quality_score + 0.25×timing_score` 并限制到 0-1；timing 未过关时只能观察。主题雷达候选进入主线引擎前还要用当日概念或行业元数据复核主题归属，旧快照标签不能单独形成主线种子。

---

## 6. 相关代码

| 文件 | 内容 |
|------|------|
| `core/sector_rotation.py` | 板块状态判定和 `SECTOR_STATE_SCORE_BONUS` |
| `core/wyckoff_engine.py` | L3 `layer3_sector_resonance()` 和行业/概念共振 |
| `core/mainline_engine.py` | 主线候选评分、状态分类和 timing gate |
| `core/market_trade_mode.py` | 水温到 AI / 推荐 / 执行权限的统一口径 |
| `core/ai_candidate_allocation.py` | Trend / Accum 配额与 dynamic shadow |
| `core/theme_radar.py` | 中长线主题雷达、短周期 `rotation_watch` Shadow 和主题候选池；只有中长线主题可供主线候选晋级 |
| `workflows/sector_continuity_runtime.py` | 板块延续性报告和概念热度历史 |
| `workflows/wyckoff_funnel.py` | 主漏斗编排与报告指标 |
