# 03. 核心架构与业务管线 (System Architecture)

本文描述生产管线的业务理解。当前架构、Actions、表结构与缓存窗口的事实口径，以主仓库 [`docs/ARCHITECTURE.md`](https://github.com/YoungCan-Wang/Wyckoff-Analysis/blob/main/docs/ARCHITECTURE.md) 为准。

---

## 1) 全局调度：GitHub Actions

系统由两个核心定时任务驱动：
- `Wyckoff Funnel`：北京时间 **周日到周四 18:25**（UTC `25 10 * * 0-4`）
- `Premarket Risk`：北京时间 **周一到周五 08:20**（UTC `20 0 * * 1-5`）

说明：GitHub Actions 运行在临时容器中，配置来自 **GitHub Secrets**，不是运行时读取本地 `.env` 文件。

---

## 2) 主流水线：`daily_job.py`

`daily_job.py` 串联三段：
1. **Step2 - `wyckoff_funnel.py`**：全市场筛选 + 飞书候选推送
2. **Step3 - `step3_batch_report.py`**：候选股批量 AI 研报 + RAG 防雷
3. **Step4 - `step4_rebalancer.py`**：私人账户 OMS 决断 + Telegram 私密推送

其中：
- Step2 失败会使任务失败（阻断）
- Step3/Step4 可降级（按当前实现，不一定阻断整条流水线）

---

## 3) Step2：Wyckoff Funnel 计算引擎

`core/wyckoff_engine.py` 是纯计算核心，按四层筛选：
- Layer1：流动性与基础质量过滤（主板/创业板、ST、市值、成交额）
- Layer2：六大独立通道强弱过滤（主升浪、点火破局、潜伏、吸筹、地量蓄势、暗中护盘）
- Layer3：行业特征打标（弱过滤，仅计算 Top 行业但不强行剔除标的）
- Layer4：威科夫触发器检测（SOS / Spring / LPS / EVR 等量价博弈痕迹）

补充：生产脚本在 Step2 外层还做宏观水温/广度分析与参数动态调节。

---

## 4) Step3：LLM 批量研报

Step3 输入为 Step2 候选，不直接喂原始长表，而是构造结构化特征切片给模型。

能力边界：
- 将全量候选标的合并，通过高密度结构化特征切片一次性投喂给大模型
- 要求输出清晰的 **三阵营** 决策（逻辑破产 / 储备营地 / 处于起跳板），明确 T+1 操作建议
- 主研报之外可单独生成 **合规版市场观察简报**：只使用市场水温、风格分布、行业聚集、RAG 剔除数量等脱敏统计，不输出个股代码、名称或交易动作词
- 不直接拥有账户执行权

RAG 防雷会在模型前后参与，命中负面事件可一票否决候选。

---

## 5) Step4：OMS 风控执行层

Step4 才是账户层决策出口：
- **实时状态签名 (State Signature)**：智能计算账户持仓状态签名，实现盘中调仓自动识别、新订单计算并作废同日失效订单
- 读取账户状态（Supabase/环境变量兜底）
- 统一预算、仓位、止损与规则约束
- 在风险状态下可强制拦截买入类动作

重要：`Premarket Risk` 任务主要负责盘前预警，不是通过“抛全局异常”直接中断主流水线。

---

## 6) 数据可复现性

系统支持将全量取数落盘为 `data/funnel_snapshots` 快照目录，用于离线回放与回测。

这使得“网络波动问题”和“策略参数效果”可以被拆开分析。

研究侧另有 `Wyckoff Strategy Shadow` workflow，在主漏斗之后运行 V1/V2 结构策略对比，输出 Markdown/JSON artifact，并在报告中记录 K 线质量统计和威科夫事件标签。其本地产物目录 `data/strategy_shadow/` 属于运行中间态，不进入主仓库版本控制。

---

## 7) 交互式 Agent Runtime

当前项目不是只有定时任务流水线，还同时维护三条交互式 Agent 运行时：

- **React Web (CF Pages) 路径** — 主力 Web 端
  - 入口：`web/apps/web/`
  - Agent：`web/apps/web/src/lib/chat-agent.ts`（Vercel AI SDK `generateText` + 10 个工具）
  - 边缘代理：`web/functions/api/llm-proxy/[[path]].ts`（CF Pages Functions）
  - 运行时：Vercel AI SDK，`maxSteps=10` 多轮工具调用
- **Streamlit 路径** — 维护模式，保留历史入口与单股/导出等能力
  - 入口：`streamlit_app.py`
  - Agent：`agents/wyckoff_chat_agent.py`
  - 运行时：Google ADK `LlmAgent` + `Runner`
- **Terminal / Textual TUI 路径** — 完整能力
  - 入口：`cli/__main__.py`
  - UI：`cli/tui.py`
  - Loop：`cli/agent.py`
  - Provider：`cli/providers/*`

三条路径复用同一批核心业务工具（主要来自 `agents/chat_tools.py`），但运行时实现不同：

- React Web 侧重点是 CF Pages 边缘部署、模型快速切换、DeepSeek R1 兼容
- Streamlit 框架仅支撑了 MVP 阶段，已不再迭代新功能
- TUI 侧重点是本地终端体验、provider fallback、后台任务、Agent 记忆、上下文压缩

补充说明：
- Terminal 栈的 loop guard 和回归 harness，见 [10. Agent Loop 与 Harness 设计](10_Tech_Agent_Loop_and_Harness.md)
