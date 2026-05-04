# 04. AI 与 RAG 集成：不要让大模型直接读 K 线

很多策略系统失败，不是因为模型不够强，而是输入结构混乱。Wyckoff-Analysis 的思路是：

- 先由量化漏斗做硬过滤
- 再把“可解释的结构特征”喂给 LLM
- 最后由 OMS 执行硬风控

---

## 1) 三条 AI 路径（不要混淆）

### A. 批量研报路径（生产主线）
- 入口：`scripts/step3_batch_report.py`
- 输入：Step2 候选股 + 结构化特征切片
- 输出：观察池/操作池/研报文本（可附 RAG 防雷剔除清单）
- 公开推送可附一份合规版市场观察简报，由 `core/compliance_report.py` 从脱敏统计生成，不暴露个股代码、名称或交易动作词

### B. 单股分析路径（交互场景）
- 入口：`core/single_stock_logic.py`
- Prompt：`core/wyckoff_single_prompt.py`
- 用途：针对指定标的做深度单点分析

### C. 对话 Agent 路径（React Web + TUI）
- React Web 入口：`web/apps/web/src/lib/chat-agent.ts`（Vercel AI SDK，10 个工具，CF Pages Functions 边缘代理）
- Terminal 入口：`cli/__main__.py` + `cli/tui.py` + `cli/agent.py`
- 工具层：`agents/chat_tools.py`（共用核心金融工具），CLI 额外扩展本地命令/文件/Web 抓取工具
- 用途：围绕持仓、行情、信号、全市场扫描、操作建议做多轮自然语言交互

注意：
- React Web 路径基于 Vercel AI SDK `generateText`（`compatibility: 'compatible'`）
- Terminal 路径基于自定义 provider + tool loop
- 两者都是”Agent”，但 runtime 机制不同，不能混为一谈
- Streamlit 路径（Google ADK）处于维护模式，保留历史入口与单股/导出等能力，新功能优先进入 React Web 与 CLI

对 Terminal loop 的 guard 和 deterministic harness，见 [10. Agent Loop 与 Harness 设计](10_Tech_Agent_Loop_and_Harness.md)

---

## 2) 为什么不直接喂原始 OHLCV 长表

直接给模型几百天原始表格会带来：
- Token 浪费
- 数值推理不稳定
- 关键信号被噪音淹没

当前做法是“特征切片”：
- 趋势与结构摘要（均线关系、位阶、关键偏离）
- 异动片段（放量、缩量、关键回踩/突破）
- 必要上下文（行业、大盘、风控提示）

---

## 3) 合规版市场观察简报

主研报仍是内部策略材料；公开/群发口径可以走合规简报：

- 输入只包含大盘水温、广度、量能、Trend/Accum 分布、行业聚集、触发形态数量和 RAG veto 数量。
- 生成链路优先使用低成本 OpenAI-compatible 通道：`OPENROUTER_*` 优先，其次 `EFFICIENCY_*`。
- 输出前会做确定性校验，拦截 6 位股票代码、个股名称和“买入/卖出/建仓/止损/目标价”等交易动作词。
- 模型不可用或校验失败时，降级为本地模板，避免因为便宜模型不稳定影响主研报发送。

---

## 4) RAG 防雷机制

RAG 作用不是“替代模型”，而是给模型补实时外部证据。

典型流程：
1. 对候选股检索近期新闻
2. 识别高风险事件关键词（立案、财务异常、债务违约等）
3. 命中则触发 veto 或强风险提示

实现位于 `integrations/rag_veto.py`，由 Step3 选择性启用。

---

## 5) 角色边界

- LLM：负责语义研判与文本决策建议
- OMS：负责资金与风险约束下的可执行动作

也就是说，**AI 建议不等于自动下单**。

---

## 6) 工程建议

- 任何模型升级前，先固定一批 snapshot 做回放对比
- 报告模板改动要和策略版本一起记录，避免结果不可比
- 先评估“稳定性”，再追求“单次高收益”
