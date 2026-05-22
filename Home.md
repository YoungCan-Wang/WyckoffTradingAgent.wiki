# WyckoffAgent Wiki

欢迎来到 WyckoffAgent 知识库。

本 Wiki 是项目的**方法论解释层**——帮助你理解系统为什么这样设计、背后的交易逻辑是什么。

如果你要查"怎么安装""怎么配置""接口长什么样"，请看主仓库文档：

| 问题 | 去哪里看 |
|------|----------|
| 安装、使用、配置 | [README.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/README.md) |
| 架构、定时任务、数据表 | [docs/ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md) |
| 漏斗策略、AI 研报、回测 | [README_STRATEGY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/README_STRATEGY.md) |
| 术语速查 | [GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md) |

---

## 目录

### 交易方法论

1. [威科夫理论入门](01_Finance_Wyckoff_Method) — Spring、LPS、SOS、EVR 是什么，系统怎么用代码识别它们
2. [量化选股指标](02_Finance_Quantitative_Metrics) — RS、RPS、ATR、乖离率等指标的含义和在系统中的用法
3. [板块轮动与大盘水温](09_Finance_Sector_Rotation_Regime) — A 股板块一日游的实证数据，以及系统如何据此控仓
4. [风险管理：本金不能亏损](13_Finance_Risk_Management) — 本金口径、安全垫、多策略组合和实盘风控门禁

### 技术实现

5. [系统架构总览](03_Tech_Architecture) — 定时管线 + 三条 Agent 交互栈的全局视图
6. [AI 集成策略](04_Tech_LLM_RAG_Integration) — 为什么不直接喂 K 线给大模型，以及 RAG 防雷机制
7. [Agent Loop 设计](10_Tech_Agent_Loop_and_Harness) — CLI Agent 的执行闭环、loop guard 和回归测试
8. [**Agent 设计专题**](11_Tech_Agent_Design) — 流式输出、工具注册、上下文压缩、记忆系统、React Loop、Provider 抽象、后台任务、Skills、TCP 超时、LLM 智能路由
9. [GitHub Actions 运维](06_Actions_Operations) — 定时任务排障指南
10. [Python 工程实践](08_Tech_Python_Engineering) — 类型注解、IO/计算分离、向量化等设计原则

### 回测与研究

11. [回测方法学](05_Backtest_Methodology) — 回测参数、两种离场口径、已知偏差
12. [为什么回测要用单利](05b_Backtest_Simple_vs_Compound) — 单利 vs 复利口径选择、过拟合过滤、wbt 工具
13. [策略变更记录](07_Strategy_Change_Log) — 不同版本的结果为什么不能直接对比
14. [策略衰减机制与对策](12_Research_Strategy_Decay) — 为什么策略必然衰减，以及系统级对抗方案

---

## 阅读建议

- **新人**：先读 01（威科夫基础）→ 03（系统全貌）→ 05（回测怎么跑）
- **开发者**：03 → 10（Agent Loop）→ 06（Actions 运维）
- **做策略研究**：先读 07（可比性规则），再跑回测
- **准备实盘**：先读 13（本金基准和安全垫），再谈仓位

---

## 设计哲学

1. **先看环境，再看个股** — 大盘水温决定仓位，选股好不如市场对
2. **AI 只做参谋，风控引擎执行** — 模型建议不直接下单，执行权在规则
3. **计算和网络完全分离** — 核心引擎只接收 DataFrame，支持离线回放
4. **本金优先于收益** — 策略可以阶段性不赚钱，但不能让本金暴露在不可恢复的亏损里
