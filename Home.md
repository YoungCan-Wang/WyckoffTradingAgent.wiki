# WyckoffAgent Wiki

欢迎来到 WyckoffAgent 的方法论与设计知识库。

当前同步基线为 `main` / Python package `0.9.158`。Streamlit 已从 `main` 退役，历史 MVP 仅保留在
`release/streamlit` 分支。

Wiki 解释“为什么这样设计”；主仓库文档维护“代码现在如何运行”。安装、配置值、工作流清单、数据表契约和
术语定义不在 Wiki 重复维护。

## 按目标开始

| 目标 | 阅读路径 |
|------|----------|
| 理解系统 | [系统产品介绍](01_Product_Overview) → [威科夫理论](02_Finance_Wyckoff_Method) → [系统架构](09_Tech_Architecture) |
| 准备实盘 | [主仓库操作手册](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/OPERATOR_PLAYBOOK.md) → [风险管理](05_Finance_Risk_Management) → [板块与水温](04_Finance_Sector_Rotation_Regime) |
| 做策略研究 | [回测方法学](06_Backtest_Methodology) → [单利与复利](07_Backtest_Simple_vs_Compound) → [策略衰减](08_Research_Strategy_Decay) |
| 做工程开发 | [系统架构](09_Tech_Architecture) → [AI 集成](10_Tech_LLM_RAG_Integration) → [Agent 专题](11_Tech_Agent_Design) → [Python 工程](13_Tech_Python_Engineering) |
| 排查自动任务 | [GitHub Actions 运维](12_Tech_Actions_Operations) |

完整页面目录由左侧 Sidebar 统一维护，本页不再复制一份目录。

## 权威信息在哪里

| 信息 | 唯一权威来源 |
|------|--------------|
| 安装、入口、基础配置 | [README.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/README.md) |
| 桌面端候选包、签名与发布 | [docs/DESKTOP_RELEASE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/DESKTOP_RELEASE.md) |
| 策略语义 | [README_STRATEGY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/README_STRATEGY.md) |
| 技术架构、Actions 总表、数据表 | [docs/ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md) |
| A 股阶段顺序与上下游数据流 | [docs/A_SHARE_FUNNEL_FLOW.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/A_SHARE_FUNNEL_FLOW.md) |
| 反馈与动态策略实现 | [docs/SIGNAL_FEEDBACK_LOOP.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/SIGNAL_FEEDBACK_LOOP.md) |
| 研究路线与晋级证据 | [docs/ITERATION_STRATEGY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ITERATION_STRATEGY.md) |
| 术语定义 | [GLOSSARY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/GLOSSARY.md) |
| 当前运行事实 | `main` 分支代码与 `.github/workflows/` |

## 共同边界

- 先看环境，再看主线，再看个股买点。
- AI 负责解释和风险审计，不能绕过规则、市场闸门或 OMS。
- 状态链为 `DETECTED → SURVIVED → VALIDATED → OMS_APPROVED`；库内 `confirmed` 是 `VALIDATED` 的兼容值，前两层和起跳板结构都不自动等于 BUY。
- 研究必须保留数据口径、代码版本、失效条件和回滚路径。
- Actions 成功只表示任务完成，不代表策略已经证明可赚钱。
