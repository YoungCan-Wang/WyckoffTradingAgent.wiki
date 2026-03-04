# 03. 核心架构与业务管线 (System Architecture)

本项目采用松耦合（Loose Coupling）的设计，结合了纯函数计算、批处理任务（Batch Job）、和第三方的 Serverless 模型推送。对于从 **Native Android / Java** 开发转型过来的你，可以按如下的对比快速在大脑建立映射模型。

## 📍 全局调度 —— GitHub Actions (类似 WorkManager)
股票数据每天只在盘后收盘时（15:00 后）才有定论，因此我们不需要 App 里的 `EventBus` 或者长链接。整个系统就像一个配置在手机后端的定时任务 `AlarmManager` / `WorkManager`：
每当北京时间 18:30 到来，GitHub 的服务器就会启动一台容器（Container），挂载上你的环境变量（`.env`）并依序运行所有的 Python 脚本。

## 📍 Step 2：Wyckoff Funnel (相当于 RxJava 操作符)
你在 `wyckoff_engine.py` 里看到的逻辑，就是一个超大的 `List<Stock>` 数据流过滤：
1. **Layer 1 (剥离垃圾)**: `filter { it.isMainBoard() && !it.isST() && it.avgAmount > 50M }`，剔除了死水股票。
2. **Layer 2 (大盘强弱)**: 算分，并在 `List` 排序后 `take(top25%)`，留下表现凌厉的强者。
3. **Layer 3 (行业共振)**: 使用 `groupBy { it.sector }` 分组聚合后，挑出最热的赛道。
4. **Layer 4 (微观触发)**: `map { detectSpring(it) }`，正则匹配威科夫的底部分歧信号（Spring/LPS/EVR）。

**为何设计成无副作用（Pure Function）？**
你看到在 `engine` 中没有任何发起网络获取数据的代码，就是为了让 `run_funnel` 可以被传入任意伪造、截取的“历史快照 `Snapshot`”，使得你在测试时可以直接 Replay 这个流程，而不依赖外网。

## 📍 Step 3：Tape Reader (相当于 Retrofit 网络请求)
大语言模型（LLM/Gemini等）负责语义和盘口解读（见 [04. AI 与 RAG 集成](Tech_LLM_RAG_Integration.md)）。
这里相当于你做了一个极简的包装对象 `RequestDTO` 发送给云端服务器，带回后通过回调（Webhook）把报告投递到飞书。

## 📍 Step 4：OMS 订单系统 (相当于 State Machine 与 Room DB)
在全自动的系统闭环中，这一步是最危机的防线。OMS（Order Management System）维护了一个账本。
- **Supabase 对接**: 使用 `USER_LIVE` 数据集作为远程数据库（类似后端的 MySQL / 你的本地 Room 数据库）。
- **物理熔断 / Crash 模式**: 在 `premarket_risk_job.py`（盘前风控作业）中，系统会去嗅探当天的宏观情绪（比如 A50/富时开盘急跌、VIX 恐慌指数飙升）。如果判定大盘“药丸”，系统会抛出一个**全局未受检异常（Uncaught Exception）**，强制降权或驳回 AI 在 Step3 提出的所有买入（PROBE/ATTACK）动作。

---
💡 **扩展缩略语（Abbreviations）：**
- **OMS / O&E (Order Management Scheme / Execution)**：用于处理资产配置、防止穿仓、控制单比资金量（Position Sizing）的系统。
- **POJO (Plain Old Java Object)** / **DTO (Data Transfer Object)**：这里指我们在输送给大模型时，提纯清洗过的 K 线截面数据包，屏蔽了无意义的长序列历史以节省 Token 和计算注意力（Attention）。
