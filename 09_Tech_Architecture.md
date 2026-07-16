# 系统架构总览

WyckoffAgent 有两种运行模式：**定时管线**（自动跑，无人值守）和 **交互 Agent**（用户对话触发）。

---

## 术语速查

| 英文术语 | 中文释义 |
|---|---|
| Agent | 智能体，能根据用户目标自主调用工具并组织答案 |
| CLI | 命令行界面，通过终端命令使用 |
| TUI | 终端图形界面，在终端里提供类 GUI 交互 |
| Web | 网页端，浏览器里的在线读盘室 |
| Provider | 模型适配层，把不同模型供应商统一成一套接口 |
| Tool Schema | 工具定义，告诉模型工具名、参数和用途 |
| MCP | 模型上下文协议，给外部 Agent 暴露本项目工具 |
| Workflow | GitHub 自动任务 |
| Universe | 股票池，某个市场可扫描的标的集合 |
| Snapshot | 快照，把某次行情或回测输入固定下来 |

---

## 1. 定时管线（GitHub Actions）

每天自动执行的批处理流水线以 `scripts/daily_job.py` 为 CLI 入口，实际编排在 `workflows/daily_job.py`：

```
Step2（全市场筛选）→ Step2.5（信号确认）→ Step3（AI 研报）→ Step4（持仓决断）

独立执行链：日漏斗（盘后）→ 主线候选 → confirmed → 次日尾盘 BUY/WATCH/SKIP。
```

```mermaid
flowchart LR
  A["Wyckoff Funnel<br/>17:17"] --> B["Step2<br/>主线漏斗"]
  B --> C["Step3<br/>AI 研报"]
  C --> D["Step4<br/>OMS 决断"]
  D --> E["signal_observations<br/>记录信号样本"]
  E --> F["Signal Feedback<br/>23:30"]
  F --> G["signal_health_daily<br/>signal_registry"]
  G --> H["下一轮漏斗<br/>动态策略读取"]
```

### Step2：主线漏斗

- 入口：`workflows/wyckoff_funnel.py`
- 核心引擎：`core/wyckoff_engine.py`（纯计算，不做网络请求）
- 主线引擎：`core/mainline_engine.py`（概念热度、中长线主题雷达、财务质量、timing gate）；`core/theme_radar.py` 的短周期 `rotation_watch` 只进入 Shadow 报告，不参与正式候选晋级
- 多车道筛选：L1 基础过滤（生产默认 25 亿市值、4000 万日均成交额）→ L2 八通道强度 → Mainline / Candidate Lane → L3 行业/概念共振 → L4 威科夫触发 → L5 退出信号
- 数据质量门禁：生产任务要求至少95%的 OHLCV 和两个基准指数对齐目标交易日，否则硬失败；日期新鲜但市值/可选财务覆盖不足时才降级为 `degraded + observe_only`
- 诊断输出：报告展示 RPS universe、OHLCV 数据源分布，以及 L1-L4 各层输入、通过、淘汰数量和原因
- 报告层级：先展示“一眼结论”和“主线与轮动”，再展开候选与详细市场证据；轮动发现和交易许可分开呈现，卡片颜色与字号层级不参与策略计算
- 结构对照：`core/wyckoff_structure.py` 在 L3 幸存者上生成 `structure_shadow`，用测试次数、ATR 归一化宽度和漂移评价区间，比较 Spring/LPS/SOS/EVR 的正式与动态区间命中；只写 metrics，不改变正式 `triggers`、候选、回测成交或 OMS
- L4 细节：正式 Spring 用近期 swing low 中位数抗单点噪声，样本不足回退最低收盘价；SOS 同时要求均量倍数和历史量能分位
- 市场截面工具：`get_market_overview(trade_date, include_breadth)` 可查最新或指定历史交易日；宽度模式同时返回上涨、下跌、平盘家数及涨跌幅分布，用同日数据区分“指数方向”与“个股宽度”
- 水温分层：站上 MA20 的股票占比表示中期结构，当日上涨家数占比和涨跌幅中位数表示短期赚钱效应。`CRASH` 全局禁止新仓，但此前左侧观察候选若在尾盘完成下破支撑后收回，可进入候选级 `CRASH_LEFT_PROBE`，仅开放 Top1、2% PROBE；市场价格和广度继续确认后才进入 `PANIC_REPAIR_CONFIRMED`，并开放5%小额 PROBE；中期强+当日普跌降为 `CAUTION`
- 漏斗 `selected_for_ai` 与 Step3 实际输入保持一致，先完成三阵营 AI 复核；未确认候选即使被模型评为起跳板也只能观察，正式执行仍需信号确认、尾盘二次确认和 OMS 风控
- 报告将 `起跳板结构 A/B/C` 与跨日信号状态拆开：A/B/C 是当日结构完整度，`pending/confirmed/expired` 才是后续 2～3 个交易日的确认结果；OMS 只做最终核准，不产生 `confirmed`
- 损失护栏将单 EVR、单 LPS 和单 Trend Pullback 默认降为观察；仅状态已是可交易的主线候选可跳过该观察限制，仍需通过分数、市场环境、弱确认与过热检查；主线观察和过热不追不豁免
- 结果推送飞书

### Step2.5：信号确认

- L4 触发信号按类型使用 2-3 天 TTL；趋势/主线候选可在信号后 0-1 天快速确认
- 防止"假信号"直接触发买入

### Step3：AI 批量研报

- 入口：`workflows/step3_batch_report.py`
- 将候选股的结构化特征切片喂给大模型
- 输出三阵营分类：逻辑破产 / 储备营地 / 起跳板
- 输入并原样展示程序确定的 `candidate_theme / candidate_phase / candidate_role`；模型不能重判主线
- `confirmed` 和起跳板仍不是 BUY，金额、仓位比例和股数由 OMS 决定
- 生产默认 `veto_only`：三阵营只对规则准入候选提供风险审计，“逻辑破产”可否决，但“起跳板”不能绕过确认链或升级风险权限；`shadow` 仅记录对照
- `tradeable_l4` 先收集全部通过形态与损失护栏的质量候选，再把主线、主题和战略补位放入同一排序；最终最多送审 8 只、同一行业最多 2 只，不再用 Trend/Accum 固定配额误杀高质量形态
- RAG（检索增强生成）防雷：命中负面新闻可一票否决

### Step4：持仓决断

- 入口：`workflows/step4_rebalancer.py`
- 读取账户状态
- 综合研报 + 持仓 + 风控，输出 EXIT/TRIM/HOLD/PROBE/ATTACK 指令
- 入口由程序的跨日确认、数据质量、市场闸门和候选护栏决定，不再把 Step3 起跳板作为硬入口；AI 对外部新仓最多给 PROBE，不能把规则观察结论升级为买入
- 尾盘同样默认 `veto_only`：AI 只能降级或否决规则结论，不能把 `WATCH` 升级为 `BUY`；无 AI 结果时继续使用规则结论
- 市场信号缺失、过期或当日只有盘前数据时统一标记为 `UNKNOWN`，OMS 按 fail-closed 禁止 PROBE/ATTACK，仍允许 HOLD/TRIM/EXIT；尾盘同时分别校验 benchmark 与 premarket，任一硬拦截即禁止新开仓，分层允许信号取交集，不得让另一侧的 `NORMAL` 稀释未知或防守状态
- Agent 本地命令仅允许明确的只读集合，网页抓取逐跳防 SSRF，本地 Dashboard 使用随机令牌与 Host/Origin 校验；云用户凭据不得回退到运维者本机配置
- 推送到 Telegram

### Signal Feedback：信号反馈闭环

- 入口：`scripts/signal_feedback_job.py`
- 时间：北京时间周一到周五 23:30
- 读取 `signal_observations`，计算 1/3/5/10/20 日收益和回撤
- 写入 `signal_outcomes`、`signal_health_daily`、`signal_registry`
- 下一轮漏斗按 `FUNNEL_DYNAMIC_POLICY=off|shadow|on` 决定是否使用动态策略

```mermaid
flowchart TD
  A["signal_observations"] --> B["signal_outcomes"]
  B --> C["signal_health_daily"]
  C --> D["signal_registry"]
  D --> E{"动态策略模式"}
  E -- "off" --> F["静态配额"]
  E -- "shadow" --> G["静态推荐 + shadow 差异落库"]
  E -- "on" --> H["动态配额正式生效"]
```

### 其他定时任务

| 任务 | 功能 |
|------|------|
| 盘前风控 | A50 + VIX 监测，四档预警 |
| 尾盘策略 | 规则打分 + LLM 复判；通常 confirmed 才 BUY；RISK_ON/弱市默认禁新开；`CRASH_LEFT_PROBE` 仅允许 Top1、2% 左侧试探；持仓时间管理 |
| 执行纪律 | `execution_playbook` 写入日漏斗/尾盘/OMS 报告顶部 |
| 形态复盘重定价 | 同步收盘价，计算累计收益 |
| 信号反馈闭环 | 盘后验收 L4 信号表现，更新动态策略状态 |
| 回测网格 | 跨周期精简 matrix，包含固定持有和风控退出对照；参数稳定性必须完整覆盖近期、牛市、熊市，并输出 walk-forward 样本外验证 |
| 策略消融 | `strategy_compare` 复用回测快照，以固定退出参数并行运行 A/B/C/D/E，单独生成收益/回撤、实际处理暴露和规则组 walk-forward，不污染参数网格 |
| 港股 / 美股漏斗 | 独立 universe + TickFlow 批量日线扫描 |

---

## 2. 交互 Agent（三条栈 + 维护入口）

用户通过自然语言与系统对话，Agent 自主决定调用哪些工具。

### CLI（命令行）/ TUI（终端图形界面）栈（功能最全）

- 入口：`cli/__main__.py`
- UI：`cli/tui.py`（全屏终端界面）
- Agent Loop：`cli/runtime.py`；测试与生产统一使用 `AgentRuntime`
- Provider（模型适配层）：`cli/providers/`（OpenAI-compatible，OpenAI 兼容接口；支持多模型切换和 fallback（故障切换））
- 工具：`cli/tools.py` 暴露 22 个 Tool Schema（工具定义）；其中 21 个由 `_register_tools()` 绑定执行函数，`check_background_tasks` 由 `ToolRegistry.execute()` 特判返回后台任务状态
- 特有能力：后台任务、分层 Agent 记忆（L1 原子 / L2 场景 / L3 画像）、上下文压缩、Skills 扩展

### React Web（网页端）栈（主力 Web 端）

- 前端：`web/apps/web/`
- Agent API（智能体接口）：`web/apps/api/src/routes/chat.ts`；前端状态与请求入口在 `web/apps/web/src/features/reading-room/chat-state.ts`
- 运行时：Vercel AI SDK（Vercel 的 AI 工具包）`streamText`（流式文本生成），`stopWhen: stepCountIs(10)` 控制最多 10 步工具循环
- 运行环境：Cloudflare Worker（`web/apps/api/wrangler.toml`）
- 工具：14 个 Web（网页端）工具（不含命令执行、读写文件、委派子 Agent 等本地能力）

### MCP Server（模型上下文协议服务）栈

- 入口：`mcp_server.py`
- 协议：FastMCP / stdio（标准输入输出通信）
- 定位：给 Claude Code、Cursor 等外部 Agent 暴露 Wyckoff 工具
- 工具：当前注册 15 个 MCP tool，按历史查询、行情/引擎、用户数据/LLM 三类能力分组；历史查询会本地优先并按能力远端兜底，并非纯本地权限层
- 注意：MCP（模型上下文协议）只提供单次工具调用，不负责多轮对话编排

### 业务工具能力

CLI（命令行）/ MCP（模型上下文协议）的 Python 业务工具分布在 `agents/*_tools.py`；CLI 的注册、审批、后台任务和 Tool Schema（工具定义）在 `cli/tools.py`。Web（网页端）在 `web/apps/api/src/routes/chat.ts` 注册工具，执行函数来自 `web/packages/shared/src/chat-tools.ts`，不与 Python 工具层共享实现。

| 工具 | 能力 |
|------|------|
| `search_stock_by_name` | 模糊搜索股票 |
| `analyze_stock` | 单股诊断 / 行情查询 |
| `portfolio` | 查看持仓 / 批量健康扫描 |
| `update_portfolio` | 增删改持仓 |
| `get_market_overview` | 大盘水温 |
| `screen_stocks` | 主线漏斗筛选 |
| `generate_ai_report` | AI 研报 |
| `generate_strategy_decision` | 持仓决策 |
| `query_history` | 查历史推荐/信号/尾盘记录 |
| `evaluate_recommendation_events` | 只读评估近期推荐事件及命中表现 |
| `run_backtest` | 回测 |

CLI（命令行）栈还提供：`get_market_history`、`check_background_tasks`、`ask_user_question`、`execute_skill`、`delegate_to_research`、`delegate_to_analysis`、`delegate_to_trading`、`exec_command`、`read_file`、`write_file`、`web_fetch`。其中 `exec_command`、`write_file`、`update_portfolio` 是高风险工具，需要运行时审批。

---

## 3. 数据流

```
行情数据源 → 统一行情仓库层 → 引擎计算 → 结果存储 → 推送通知
            ↗ A 股：tickflow → tushare → akshare → baostock → efinance（五级自动降级）
            ↗ 港股 / 美股：TickFlow + 本地 universe
```

- 日线行情通过 `integrations/stock_hist_repository.py` 直接从数据源拉取，不再走 Supabase 行情缓存
- Supabase 用于用户配置、持仓、形态复盘、市场信号、信号反馈、任务结果、主题雷达等业务数据
- 主线语义从 `recommendation_tracking` 进入 `signal_pending`，尾盘 BUY 时连同三项评分固化到 `tail_buy_history`，用于后续收益归因
- 本地 SQLite（本地轻量数据库）用于 CLI（命令行）离线状态、同步副本和记忆等本地能力
- `data/market_universes/*.txt` 维护港股 / 美股 / ETF universe 代码清单

---

## 4. 关键设计原则

| 原则 | 体现 |
|------|------|
| 计算与 IO 分离 | `wyckoff_engine.py` 不做任何网络请求，只接受 DataFrame |
| 容错降级 | 数据源链式降级、RAG（检索增强生成）失败不阻断主流程、合规简报降级为模板 |
| 快照可复现 | 行情落盘为 snapshot（快照），回测全程离线回放 |
| Loop 约束模型 | CLI direct 模式默认启用 Loop Guard；裸 `AgentRuntime` 可按参数关闭，workflow task 则按步骤声明必需工具（详见第 11 篇） |

`main` 不包含 Streamlit 运行时代码；历史 Streamlit MVP 只保留在 `release/streamlit` 分支。
