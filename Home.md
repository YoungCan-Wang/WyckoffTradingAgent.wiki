# Welcome to Wyckoff-Analysis Wiki

欢迎来到 **Wyckoff-Analysis** 官方知识库！
本项目是一个将 **量化初筛、威科夫技术分析、大语言模型（LLM）盘口推演与严格的订单风控（OMS）** 结合的 A 股交易和回测系统。

作为一个介于“金融量化理论”与“软件工程架构”之间的复杂交叉项目，我们决定在 Wiki 中将知识体系分为**【金融交易篇】**和**【代码技术篇】**，帮助你全栈理解这套系统。

---

## 📘 知识库导航

### 🌟 金融交易篇 (Financial & Trading)
解析系统背后的量化模型、交易理论与指标定义。
* [01. 威科夫理论：探寻主力的足迹 (Wyckoff Method)](Finance_Wyckoff_Method.md)
* [02. 量化选股因子：截面强弱与防守带 (Quantitative Metrics)](Finance_Quantitative_Metrics.md)

### 💻 代码技术篇 (Technical & Code Architecture)
解析系统的代码运转原理、模块抽象以及如何用现代软件工程治理“炒股”这件小事。
*(为了帮助 Android / Java 开发者快速理解，文中包含了诸多 MVC/MVVM 的概念类比)*
* [03. 核心架构与业务管线：四层漏斗与风控 (System Architecture)](Tech_Architecture.md)
* [04. AI 与 RAG 集成：不要让大模型直接读 K 线 (LLM & RAG Integration)](Tech_LLM_RAG_Integration.md)

---

## 项目设计哲学
1. **先选容错环境，再选个股**：宁可漏杀，绝不在极端恶劣的市场环境（Crash 熔断）下强行买入。
2. **AI 只负责参谋，OMS 负责扣扳机**：严格剥夺 AI 的账户执行权，将资金预算、止损点风控彻底锁死在代码端。
3. **数据快照隔离**：所有的漏斗运算都不直接依赖网络，而是基于 `Snapshot` 日终快照触发，确保了系统可以无限回测重播。

> 「由系统机器代劳，冷冰冰地隔绝 4995 只高危渣滓；把幸存的 5 份附带详尽防守带的盘口档案，呈现于你的桌面之上。」
