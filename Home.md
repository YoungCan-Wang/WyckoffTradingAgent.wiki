# WyckoffAgent Wiki

欢迎来到 WyckoffAgent 知识库。

当前同步基线为 `main` / Python package `0.9.156`。Streamlit 已从 `main` 退役，历史 MVP 仅保留在 `release/streamlit` 分支。

本 Wiki 是项目的**方法论解释层**：它解释系统为什么这样设计、背后的交易逻辑是什么，以及哪些规则不能被 AI 推荐和短期收益带偏。

阅读约定：页面里出现关键英文术语时，尽量采用 `英文（中文释义）` 的形式；如果遇到未解释的缩写，优先查主仓库 [GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md)。

如果你要查安装、配置、接口、数据表或术语定义，请优先看主仓库文档：

| 问题 | 去哪里看 |
|------|----------|
| 安装、使用、配置 | [README.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/README.md) |
| 架构、定时任务、数据表 | [docs/ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md) |
| 漏斗策略、AI 研报、回测 | [README_STRATEGY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/README_STRATEGY.md) |
| **实盘怎么用（日漏斗×尾盘）** | [docs/OPERATOR_PLAYBOOK.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/OPERATOR_PLAYBOOK.md) |
| A 股漏斗执行链路 | [docs/A_SHARE_FUNNEL_FLOW.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/A_SHARE_FUNNEL_FLOW.md) |
| 术语速查 | [GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md) |

---

## 先读哪几篇

### 新人理解系统

[系统产品介绍](01_Product_Overview) → [威科夫理论入门](02_Finance_Wyckoff_Method) → [量化选股指标](03_Finance_Quantitative_Metrics) → [系统架构总览](09_Tech_Architecture)

先搞清楚系统要解决什么问题，再看量价结构、指标分层和工程架构。具体术语定义查 [GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md)。

### 准备实盘

[主仓库操作手册 OPERATOR_PLAYBOOK](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/OPERATOR_PLAYBOOK.md) → [风险管理：本金不能亏损](05_Finance_Risk_Management) → [板块轮动与大盘水温](04_Finance_Sector_Rotation_Regime) → [回测方法学](06_Backtest_Methodology)

实盘先看**日漏斗×尾盘串联纪律**、本金基准和安全垫，再谈选股。AI 可以给建议，但资金暴露必须由风控规则决定。

### 做策略研究

[回测方法学](06_Backtest_Methodology) → [为什么回测要用单利](07_Backtest_Simple_vs_Compound) → [策略衰减机制与对策](08_Research_Strategy_Decay)

这里重点是口径一致、结果可比、识别过拟合，以及理解策略上线后为什么必然衰减。

### 做工程开发

[系统架构总览](09_Tech_Architecture) → [AI 集成策略](10_Tech_LLM_RAG_Integration) → [Agent 设计专题](11_Tech_Agent_Design) → [Python 工程实践](13_Tech_Python_Engineering)

先看系统边界，再看 Agent 执行闭环、上下文、后台任务和工程约束。

---

## 完整目录

### 产品总览

1. [系统产品介绍](01_Product_Overview) — 产品定位、核心工作流、使用场景和边界

### 交易方法论

2. [威科夫理论入门](02_Finance_Wyckoff_Method) — 系统如何把 Wyckoff 信号变成可执行筛选证据
3. [量化选股指标](03_Finance_Quantitative_Metrics) — RS、RPS、ATR 等指标在漏斗中的分工
4. [板块轮动与大盘水温](04_Finance_Sector_Rotation_Regime) — A 股板块一日游的实证数据，以及系统如何据此控仓
5. [风险管理：本金不能亏损](05_Finance_Risk_Management) — 本金口径、安全垫、多策略组合和实盘风控门禁

### 回测与研究

6. [回测方法学](06_Backtest_Methodology) — 回测参数、两种离场口径、已知偏差
7. [为什么回测要用单利](07_Backtest_Simple_vs_Compound) — 单利 vs 复利口径选择、过拟合过滤、wbt 工具
8. [策略衰减机制与对策](08_Research_Strategy_Decay) — 为什么策略必然衰减，以及系统级对抗方案

### 技术实现

9. [系统架构总览](09_Tech_Architecture) — 定时管线 + 三条 Agent 交互栈的全局视图
10. [AI 集成策略](10_Tech_LLM_RAG_Integration) — 为什么不直接喂 K 线给大模型，以及 RAG（检索增强生成）防雷机制
11. [Agent 设计专题](11_Tech_Agent_Design) — 流式输出、工具注册、上下文压缩、记忆系统、ReAct Loop（推理-行动循环）、后台任务、Skills（技能模板）、Provider（模型适配层）抽象
12. [GitHub Actions 运维](12_Tech_Actions_Operations) — 定时任务排障、信号反馈闭环和动态策略开关
13. [Python 工程实践](13_Tech_Python_Engineering) — 运行基线、计算/IO 分层、存储边界和质量门禁

---

## 内容边界

- `GLOSSARY.md` 负责术语定义和英文缩写。
- Wiki 负责方法论、设计取舍和系统映射。
- README 系列负责安装、配置、命令和接口。

---

## 设计哲学

1. **先看环境，再看主线，再看个股** — 大盘水温决定仓位，主线决定视野，个股只解决买点
2. **本金优先于收益** — 策略可以阶段性不赚钱，但不能让本金暴露在不可恢复的亏损里
3. **AI 只做参谋，风控引擎执行** — 模型建议不直接下单，执行权在规则
4. **计算和网络完全分离** — 核心引擎只接收 DataFrame，支持离线回放
5. **研究必须可复盘** — 每次策略变更都要保留口径，否则收益对比没有意义
