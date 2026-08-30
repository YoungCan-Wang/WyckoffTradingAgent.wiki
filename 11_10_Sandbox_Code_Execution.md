# (十) 云端沙箱代码执行（run_python_research）

读盘室在沙箱开启且当前用户是有效星球会员时，会向模型注入一个额外工具 `run_python_research`：用户明确提出计算需求并确认后，把一段有限的 Python 研究脚本送进一次性的云端 microVM 执行，结果异步回填到发起它的那条对话。

本页解释这条链路的机制与设计取舍。控制面协议（端点、状态机、重试、日志字段）见[系统架构总览](09_Tech_Architecture)的沙箱段落；具体数值（超时、TTL、额度、资源限制）的唯一真源是主仓库 [docs/ARCHITECTURE.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/docs/ARCHITECTURE.md)，本页不复制维护。

## 为什么需要一个"执行面"

Web 通道跑在 Cloudflare Worker 上，天然不能执行任意 Python；而"让模型算数"又不可靠——统计、回测切片这类计算需要确定性执行。系统的答案是把**控制面**和**执行面**分开：

| 面 | 位置 | 职责 |
|---|---|---|
| 控制面 | Cloudflare Worker（`web/apps/api`） | 鉴权、星球会员校验、输入校验、额度、排队、状态机、HMAC 签名 |
| 执行面 | Vercel sandbox-bridge（`web/apps/sandbox-bridge`） | 验签后创建无网络、无密钥、用完即删的 Python microVM |

Vercel Sandbox 的 Node SDK 只存在于 bridge 一侧；Worker 和 Pages 兼容入口都不加载它。两面之间只有一个 HTTPS 端点，用带时间戳的 HMAC 签名互信（时钟偏差窗口内有效），密钥不进 git、不回传浏览器、不进沙箱。

## 端到端旅程

1. **注册**：`worker-chat.ts` 只在 `AGENT_SANDBOX_ENABLED=true` 且用户通过星球会员校验时注入工具；非星球会员在模型侧根本看不到这个能力，不会出现"审批完才发现没权限"。
2. **审批**：工具声明 `needsApproval: true`，Vercel AI SDK 在协议层要求用户确认，system prompt 只是第二道约束。
3. **入队**：确认后 execute 复检星球会员身份，并在入队边界统一检查沙箱创建额度（每用户每日上限 + 最小提交间隔，REST 和聊天工具共用同一份配额）；已配置 Redis 但限额服务不可用时拒绝创建，不降级到本地计数。一个 Redis 原子占位还限制每个用户同时只有一个 `queued` 或 `running` 任务；通过后写入 Redis `queued` 记录并发消息到 Cloudflare Queue。脚本只在队列消息中传递，不落 Redis、不进日志。
4. **消费**：单并发消费者用 Redis 租约领取任务，签名调用 bridge；bridge 创建 `python3.13`、`deny-all`、单 vCPU 的一次性沙箱，截断 stdout/stderr 后连同用量写回 Redis 终态，沙箱本体 stop + delete。
5. **回填**：推送为主、轮询兜底。存在未终态任务时，前端向 `GET /api/agent-runs/ws` 建立 WebSocket 连接，消费者在任务进入 `running` 或终态时把记录 POST 给按用户命名的 `AgentRunNotifier` Durable Object，由它广播到该用户所有打开的标签页；推送在线时轮询放宽到 15 秒，断开则回落到 2 秒轮询 `GET /api/agent-runs/:id`。工具返回排队记录时就把输出合并回原调用，仅移除已被输出取代的同 `toolCallId` 审批副本；此后轮询覆盖浏览器里保存的所有对话，并将状态**先写入所属对话的 localStorage，再在该对话仍在前台时更新 live chat**。用户点"解读结果"时，Worker 会再次移除旧对话中已有后续输出的早先审批副本，再把合法的工具结果序列交给模型。

## 关键设计取舍

**至少一次投递，而不是恰好一次。** Cloudflare Queue 是 at-least-once：瞬时基础设施故障按指数退避重试，耗尽后进死信队列；Python 非零退出码是用户计算的终态失败，不重跑。因此脚本必须是有限、无外部副作用的研究计算——它可能被执行两次，链路不为"恰好一次"付出复杂度。

**租约与调用超时的不变式。** 消费者领取任务靠 Redis 租约（180 秒）防止重复投递并行执行；Worker 调 bridge 的请求会在"沙箱超时 + 30 秒"后主动中止。这条不变式（**调用寿命 < 租约寿命**）保证挂起的调用先于租约失效，重复投递永远不会和一个还活着的执行窗口重叠——这是分布式任务系统里 fencing 思想的最小实现。

**终态回填先持久化、后更新内存。** 轮询发现终态时先 `replaceToolOutput` 写进所属对话的 localStorage，若该对话仍在前台再同步 live chat。顺序反过来的话，用户在回填瞬间切走对话会让结果只更新了内存态，Redis TTL 过期后永久丢失。对话保存器合并时也优先保留已存储的终态，防止滞后的内存快照把它覆盖回去。

**工具生命周期只删除已被取代的审批副本。** 审批续传可能让 AI SDK 暂时留下一个 `approval-responded` 消息和一个同 ID 的 `output-available` 消息；排队输出出现时就保留后者并移除前者。Worker 发送模型请求前重复执行相同的窄化清理，既修复新对话，也兼容浏览器里已经保存的旧历史，避免 OpenAI 兼容协议把孤立的 `assistant tool_calls` 判为非法；其他工具输出重复或乱序则保留为可见错误，不被静默改写。

**过期即落定。** Redis 记录默认一小时过期；轮询收到 404 说明结果永远拿不回来了，前端把任务落定为"结果已过期"的失败终态并停止轮询，而不是无限重试。

**推送尽力而为，正确性归轮询。** WebSocket 升级请求带不了 Authorization 头，登录令牌经 `Sec-WebSocket-Protocol` 子协议传递，Worker 验证令牌与星球会员身份后才转交 Durable Object。DO 用 WebSocket Hibernation API，空闲连接不消耗免费套餐的 DO 时长；推送失败被静默吞掉、不影响任务状态，因为轮询兜底保证最终一致——把"及时"交给推送、把"正确"交给轮询，两条通道各自只需做好一件事。

**成本护栏放在真正的成本边界上。** 沙箱创建配额不做成 HTTP 中间件，而是放在 `enqueuePythonResearch` 里——这是唯一会消耗 Vercel 创建额度的入口，REST 和聊天两条路径自然共享同一份预算。不同于聊天 API 的可用性降级，已配置的沙箱配额服务故障会失败关闭；按用户的活动占位也避免一个用户把全局单并发队列积压满。整条链路跑在免费额度内：Cloudflare Workers/Queues/Pages + Upstash 免费层做控制面，Vercel Hobby 的 Sandbox 额度做执行面，超限时创建被拒绝而不是产生账单。

## 与 CLI 工具体系的对照

| 维度 | CLI 本地工具（`exec_command` 等） | Web 沙箱工具 |
|---|---|---|
| 执行位置 | 用户自己的机器 | 云端一次性 microVM |
| 确认机制 | `ToolRegistry` TUI 弹窗 / `ask_user_question` | AI SDK `needsApproval` 协议层审批 |
| 同步性 | 同步或后台线程 | 队列异步 + 推送回填（轮询兜底） |
| 权限边界 | 本机权限 | 星球会员 + 无网络 + 无密钥 + 额度 |
| 失败语义 | 直接报错 | 基础设施失败重试；脚本失败终态；结果可过期 |

---
返回 [系列索引](11_Tech_Agent_Design)
