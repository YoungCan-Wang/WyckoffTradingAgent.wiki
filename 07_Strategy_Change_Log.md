# 07. 策略变更记录与可比性

本页解释“为什么不同时间跑出来的胜率、命中数、AI 结论不能直接横比”。

版本事实以主仓库 [`CHANGELOG.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/CHANGELOG.md) 为准；这里保留策略层面的演进脉络和回测可比性规则。

---

## 1) 策略演进主线

### v3.x：从页面工具到对话式 Agent

- React Web 与 CLI 读盘室成为主入口，用户用自然语言触发搜索、诊断、研报、推荐跟踪与持仓分析。
- Web 端拆分为前端交互与后台 Actions 执行，重计算不再压在页面进程里。
- 推荐跟踪、市场信号栏、单股大师模式等结果更强调可解释性。
- Step3 增加合规版市场观察简报，主研报和公开脱敏摘要分离，输出口径不再混用。
- V2 结构策略进入影子对照阶段，报告开始记录结构事件标签与 K 线数据质量摘要。

### v2.1：修复策略可靠性与回测偏差

- 修复 RPS、供需摘要、markup 检测、停牌持有期、Sharpe 年化等影响可比性的核心问题。
- 新增持仓健康诊断，把持仓结构、止损状态、触发信号注入 Step4。
- 回测开始输出最大回撤、VaR95、CVaR95、最长连亏等风险指标，避免只看胜率。

### v2.0：前后台分离与推荐跟踪闭环

- Web 漏斗与批量研报改为 GitHub Actions 后台执行，页面只提交任务并读取结果。
- 新增推荐跟踪表，把“当天推荐了谁”和“后续表现如何”连接起来。
- 单股、批量、回测、导出等入口逐步统一到 320 交易日窗口。

### v1.9：三阵营研报与更克制的候选策略

- AI 研报从“继续观察/立刻建仓”升级为“逻辑破产 / 储备营地 / 处于起跳板”。
- 右侧追强不再是唯一视角，潜伏、吸筹、地量、护盘等左侧结构获得独立通道。
- 市值底线、RAG 防雷、新闻剔除、AI 输入切片等工程口径趋于稳定。

---

## 2) 哪些变更会破坏回测可比性

只要以下任一项变化，就应视为不同实验，不能直接横比：

- 股票池范围：主板/创业板、ST、科创/北交、市值与流动性阈值。
- 数据窗口：例如 240/320/400 交易日窗口，或是否启用 Supabase 缓存补齐。
- L2 通道：主升、点火、潜伏、吸筹、地量、护盘的阈值或放行逻辑。
- L3 板块：板块强度公式、Top 行业保留策略、轮动状态加权。
- L4 触发：SOS / Spring / LPS / EVR 的量价阈值。
- AI 输入：是否包含振幅、收位、成交额、市值、行业状态、RAG 结果。
- 公开报告口径：主研报、合规版脱敏简报、影子策略报告不能混作同一类 AI 结论。
- 数据质量：是否剔除或标记缺列、复权异常、OHLC 不一致、极端跳变等 K 线问题。
- Step4 风控：止损继承、ATR、宏观熔断、买入滑点保护。
- 回测退出：持有期、止损/止盈、移动止损、入场价口径、停牌处理。

---

## 3) 推荐记录模板

每次做策略实验，至少记录：

- `code_version` 或 commit hash
- `snapshot_id` / `snapshot_dir`
- `trade_date_range`
- `universe`
- `trading_days`
- `hold_days`
- `exit_mode`
- `stop_loss / take_profit / trailing_stop`
- `top_n`
- `sample_size`
- `win_rate / avg_ret / median_ret / sharpe / max_drawdown / VaR95 / CVaR95`

如果没有这些字段，就不要把两次结果放在一张表里比较。那不是回测，是“拿两个不同实验硬凑故事”。

---

## 4) 阅读建议

- 看产品变化：读 [`CHANGELOG.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/CHANGELOG.md)。
- 看当前策略：读 [`README_STRATEGY.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/README_STRATEGY.md)。
- 看当前架构与定时任务：读 [`docs/ARCHITECTURE.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/docs/ARCHITECTURE.md)。
