# Welcome to Wyckoff-Analysis Wiki

欢迎来到 **Wyckoff-Analysis** 官方知识库。

本 Wiki 是“解释层”和“研究层”，不再承担当前线上参数、表结构、cron 时间的唯一事实来源。

如果你要查当前系统怎么跑，请优先看主仓库项目文档：

| 问题 | 权威入口 |
|------|----------|
| 怎么使用、部署、配置 | [`README.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/README.md) |
| 当前架构、Actions、数据表、缓存口径 | [`docs/ARCHITECTURE.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/docs/ARCHITECTURE.md) |
| 漏斗、AI 研报、OMS、回测逻辑 | [`README_STRATEGY.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/README_STRATEGY.md) |

本 Wiki 聚焦三件事：
- 方法论：威科夫、板块轮动、大盘水温、AI Tape Reading。
- 研究笔记：回测可比性、参数变更影响、策略阶段演进。
- 运维经验：GitHub Actions 排障、LLM/RAG 使用边界、数据快照回放。

---

## 📘 导航

### 🌟 金融交易篇
- [01. 威科夫理论：探寻主力的足迹](01_Finance_Wyckoff_Method.md)
- [02. 量化选股因子：截面强弱与防守带](02_Finance_Quantitative_Metrics.md)
- [09. 板块轮动与大盘水温：A 股适配策略](09_Finance_Sector_Rotation_Regime.md) *(v2.1 新增)*
- **完整术语速查** → 主仓库 [`GLOSSARY.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/GLOSSARY.md)

### 💻 技术实现篇
- [03. 核心架构与业务管线](03_Tech_Architecture.md)
- [04. AI 与 RAG 集成](04_Tech_LLM_RAG_Integration.md)
- [10. Agent Loop 与 Harness 设计](10_Tech_Agent_Loop_and_Harness.md) *(2026-04 新增)*
- [06. GitHub Actions 运维手册](06_Actions_Operations.md)
- [08. Python 工程实践与项目设计](08_Tech_Python_Engineering.md)

### 🧪 回测与研究篇
- [05. 回测方法学](05_Backtest_Methodology.md)
- [07. 策略变更记录与可比性](07_Strategy_Change_Log.md)

---

## 当前回测口径去哪里看

回测参数变化很快，不在 Wiki 首页写死。当前口径请看：

- 主解释：[`README_STRATEGY.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/README_STRATEGY.md)
- 实际定时网格：[`backtest_grid.yml`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/.github/workflows/backtest_grid.yml)
- 回测实现：[`scripts/backtest_runner.py`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/scripts/backtest_runner.py)

---

## 项目设计哲学
1. **先选环境，再选个股**：优先排除系统性风险，再讨论个股机会。
2. **AI 只做参谋，OMS 执行风控**：模型建议不直接下单，执行权在风控引擎。
3. **快照隔离计算与网络取数**：支持离线重放与参数回测，提升可复现性。

---

## 阅读建议
- 新同学：按 `03 -> 04 -> 05` 阅读，先看系统全貌，再看 AI，再看回测口径。
- 做策略迭代：先看 `07` 再做回测，避免跨版本横向比较失真。
