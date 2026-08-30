# 系统架构总览

WyckoffAgent 同时包含无人值守的定时管线和用户触发的交互 Agent。本页只给全局地图；阶段参数、工作流
时间、工具数量和数据表字段统一由主仓库文档与代码维护。

## 1. 全局地图

```mermaid
flowchart TB
  M["行情与元数据"] --> F["A/H/US/ETF 漏斗"]
  F --> C["候选与信号确认"]
  C --> R["AI 风险审计"]
  R --> O["市场闸门 + OMS"]
  C --> T["OMS 唯一允许买入区间"]
  O --> S["Supabase / SQLite / 报告"]
  T --> S
  S --> B["outcomes / health / registry"]
  B -. "下一轮读取" .-> F

  U["用户"] --> W["Web Agent"]
  U --> L["CLI / TUI Agent"]
  U --> P["MCP Tools"]
  W --> M
  L --> M
  P --> M
```

核心边界只有三条：

1. 行情计算和网络 IO 分层，核心引擎接收结构化数据后纯计算。
2. AI 可以解释、否决或降级，不能把观察状态升级成交易许可。
3. 日漏斗负责发现候选，跨日确认决定准入，OMS 把 AI 入场区间、ATR 与防追高约束收敛成唯一允许区间；次日开盘价不在区间内就放弃。

## 2. 定时管线的阶段职责

| 阶段 | 唯一职责 | 不能做什么 |
|------|----------|------------|
| Step2 漏斗 | 市场环境、主线、量价结构和候选收敛 | 不直接产生可执行 BUY |
| Step2.5 确认 | 把 `pending` 按后续价格转为 `survived / confirmed / expired`；`confirmed` 对应需求已验证的 VALIDATED | 只提供准入状态，不直接下单 |
| Step3 AI 研报 | 对规则候选做解释与风险审计 | 不计算仓位、不越过规则准入 |

Step3 默认总输入 5 只，跨日 `VALIDATED` 优先保留最多 3 席，剩余席位再从当日 `selected_for_ai` 按漏斗顺序填充，避免已验证信号被上下文上限裁掉。
| Step4 OMS | 结合账户、市场闸门和风控生成带严重度与时机的持仓动作 | 不创造上游未批准候选；WARNING/待确认动作不生成卖单；不持久化未成交 EXIT 止损 |
| 持仓诊断 | 用建仓后的日线结构检查已有仓位 | 不用建仓前高点反杀新仓；`buy_dt` 缺失时 fail-closed；不因当前账户集中度机械卖出；不替代 OMS |
| Signal Feedback | 增量计算后续收益、回撤和信号健康度；周五续跑 Reflection Shadow | 不重复计算已完成 horizon，不在同一轮反向修改已完成结果 |

A 股完整阶段顺序和写表关系见主仓库
[A_SHARE_FUNNEL_FLOW.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/A_SHARE_FUNNEL_FLOW.md)；
`off / shadow / on` 的实现与晋级语义见
[SIGNAL_FEEDBACK_LOOP.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/SIGNAL_FEEDBACK_LOOP.md)。

## 3. 三条交互通道

| 通道 | 运行时 | 适合场景 | 关键限制 |
|------|--------|----------|----------|
| Web | Cloudflare Worker + Vercel AI SDK | 在线读盘室、浏览器工具调用 | Hono 中间件统一请求防护；独立 TypeScript 工具层，不使用 CLI 本地记忆 |
| CLI / TUI | Python `AgentRuntime` / `WorkflowExecutor` | 本地深度研究、多阶段任务 | 高风险工具需要确认，复杂任务受循环和步骤上限保护 |
| MCP | FastMCP stdio | Claude Code、Cursor 等外部 Agent | 只提供单次工具调用，不负责会话编排 |

生产 React 通过统一的 API URL 调用独立 `wyckoff-api` Worker；Pages Functions 仅保留为同源兼容入口。Web API 公共中间件依次处理请求 ID、安全响应头、CORS 和 256 KiB 请求体上限，聊天 POST 在 Supabase JWT 鉴权后执行用户限流。配置 `UPSTASH_REDIS_REST_URL` 与 `UPSTASH_REDIS_REST_TOKEN` 时，额度由 Upstash Redis REST 跨 Worker 实例共享；未配置或 Redis 故障时使用本地软限流，并通过 `X-RateLimit-Backend` 标出 `local` 或 `local-fallback`。Redis 只保存可过期的协调状态，持仓、订单、信号和审计数据仍以 Supabase 为准。

`main` 的 CI 成功后，Worker 只在 API、共享运行时或 Web 锁文件变化时自动部署该次 CI 的精确提交；工作流通过 `pnpm --filter @wyckoff/api run deploy` 显式调用 package script，避免被 pnpm 同名内置命令解析。部署后从当前 100% deployment 核对提交消息与 version ID，再检查远程控制 Durable Object binding、健康端点和鉴权路由；migration tag 以受版本控制的 Wrangler 配置为准，不依赖新版 version JSON 已不返回的字段。最后由生产健康检查同时确认 Worker 与 Pages。Cloudflare API Token 只需在 GitHub production environment 配置一次。

桌面端日常 push/PR CI 只跑三平台 Electron 测试，不构建安装包；只有显式手动候选构建或调用仓库的 `desktop-release` Skill 才进入 Windows/macOS 打包任务，手动候选最多保留 1 天。该 Skill 校验 `main`、递增桌面版本、等待版本提交 CI 成功，再推送与 `desktop/package.json` 一致的 `desktop-vX.Y.Z` tag；Actions 随后生成校验和并发布 GitHub Release。每天 03:30 兜底删除超过 24 小时且至少 50 MB 的 Actions artifacts，正式 tag 发布复制到 GitHub Release 后立即删除临时 artifacts。为保持零付费，Windows 包不购买 Authenticode 证书，macOS 包只做临时签名、不使用 Apple Developer ID 公证；Release 标题和说明会明确系统可能出现的未知发布者或首次打开警告。应用“设置 → 通用 → 软件更新”通过固定的 Pages 清单发现新版本，下载仍落在该仓库的 GitHub Release 资产。

Web 的星球会员可在明确确认后提交有限的 Python 研究计算：Worker 先写入用户隔离的 Redis `queued` 记录并发送到单并发 Cloudflare Queue，随后由消费者用 HMAC 交给 Vercel Node bridge，再进入无网络、自动删除的 Sandbox。POST 返回 `202` 和 `runId`；记录可查询，只有尚未领取的 `queued` 状态能取消。配置 Redis 后，沙箱额度服务不可用会拒绝创建（不会降级到本地计数）；每位用户同时只能有一个 `queued` 或 `running` 任务，防止单个用户占满全局串行队列。Queue 对 bridge、Redis 等瞬时异常最多重试三次，失败后进入死信队列并标记为 `failed`；Python 非零退出则是终态业务失败，不自动重跑。队列是至少一次投递，因此脚本只能是无外部副作用的有限研究计算，不能下单或写外部系统。每次执行用 `requestId` 和 `runId` 串联 Worker 与 bridge 的结构化日志，日志只记录状态、尝试次数、耗时、退出码、脚本字节数与资源用量，不记录脚本、输出、密钥或原始用户 ID。线上排查入口和变量说明以主仓库的 [ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md) 为准。

星球会员身份与个人模型、行情配置是两条独立边界：会员能力不会注入 TickFlow/Tushare 或模型 Key，单股分析只在用户自己的行情配置真实就绪时开放。会员到期日在 Web 与 Worker 统一按 `Asia/Shanghai` 自然日判断。

Agent Runtime、工具审批、上下文、记忆、后台任务和委派的机制解释统一放在
[Agent 工作机制](11_Tech_Agent_Design) 系列；本页不复制工具清单。

## 4. 数据边界

| 数据 | 主要去向 | 说明 |
|------|----------|------|
| 日线/分钟行情 | 统一行情仓库层 → 引擎 | A 股支持多源降级；港股、美股主要使用 TickFlow |
| 共享信号与报告 | Supabase | 保存推荐、市场信号、反馈、主题雷达和任务结果 |
| 用户持仓与设置 | Supabase，按用户隔离 | 不与共享信号混写权限 |
| CLI 状态、同步副本、记忆 | 本地 SQLite | 支持离线与跨会话能力 |
| 回测输入 | Snapshot artifacts | 固定数据口径，避免并行任务重复拉行情 |
| 强势股归因 | Daily Job review trace artifact | 保存逐股阶段与原因，不含 K 线；按交易日复用生产 as-run 证据，不新增 Supabase 存储 |
| 外部资金佐证 | Tushare 主源，AkShare 条件降级 → signal observation | 按正式候选读取龙虎榜、融资融券、大宗交易、个股资金流和沪深股通观察字段；只做解释与 outcome 复盘，不直接改变候选或 OMS |

持仓账本的所有应用写入口（CLI/MCP、Web 持仓页、Web Agent）在完整修改后统一刷新
`portfolios.total_equity`：持仓按 TickFlow 最新可用报价计价，港美股按 ECB 参考汇率折算人民币。
`add` 只插入新仓，必须带合法建仓日 `buy_dt`（`YYYYMMDD` 或 `YYYY-MM-DD`），禁止默认今天；
`update` 只更新已有持仓，目标不存在时报错且不得自动插入。成交回填走 insert/update：已有仓可改股数/成本且空 `buy_dt` 不覆盖原日期；新仓必须带合法建仓日，禁止插入无日期多头。
批量修改和成交回填只在现金与持仓均写完后估值一次；只要有一只非零持仓缺行情或汇率，就保留旧总权益并
返回告警，不能用成本价或部分市值伪装刷新成功。券商结算口径可用主仓库文档列出的 FX 环境变量覆盖。

A 股漏斗中的 ETF 增强是独立旁路：ETF 只在 L3 共振时临时加入局部输入，不写回 A 股行情池或行业映射，
因此不会进入 A 股市场广度、RPS、资金流和股票候选排序。`signal_pending` 则按
`signal_date + code + signal_type` 幂等写入，同日任意状态的既有记录都会阻止重复 pending，跨日记录互不吞并。

全市场日线主源返回部分缺口时，系统先查询当日停牌，只对仍应交易的代码启动降级链；质量门同时保留原始
全池缺口和应交易覆盖率。ETF/LOF 缺口另用基金日线接口补齐。概念连续性从 Supabase 历史表读取并在审计中
显示历史天数与连续主题数，避免把“历史可读但当日没有连续主线”误报为数据缺失。
上证与创业板基准使用 Tushare、AkShare、Baostock 三层读取，降低单一网页链异常导致市场闸门失效的风险。

当前表名、同步方向、缓存位置和 Actions 清单见主仓库
[ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md)。

## 5. 深入阅读

- 交易逻辑：[威科夫理论](02_Finance_Wyckoff_Method)、[板块与水温](04_Finance_Sector_Rotation_Regime)、[风险管理](05_Finance_Risk_Management)
- AI 边界：[AI 集成策略](10_Tech_LLM_RAG_Integration)
- 自动任务排查：[GitHub Actions 运维](12_Tech_Actions_Operations)
- Python 结构与门禁：[Python 工程实践](13_Tech_Python_Engineering)
- 策略研究与晋级：[主仓库迭代与研究治理](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ITERATION_STRATEGY.md)

`main` 不包含 Streamlit 运行时代码；历史 MVP 只保留在 `release/streamlit` 分支。
