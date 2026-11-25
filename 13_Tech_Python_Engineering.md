# Python 工程实践

本页记录当前 `main` 的工程事实与边界，不把设计目标写成已经实现的能力。

## 1. 当前运行基线

| 项目 | 当前值 |
|------|--------|
| Python 包版本 | `0.9.158` |
| Python | `>=3.11.5` |
| Node.js | `>=20` |
| pnpm | `10.33.2` |
| CLI 入口 | `wyckoff` |
| MCP 入口 | `wyckoff-mcp` |

`main` 已完全退役 Streamlit；历史 MVP 只保留在 `release/streamlit` 分支。当前产品通道是 React Web、CLI / TUI、MCP 和 GitHub Actions。

---

## 2. 计算与 IO 分层

- `core/wyckoff_engine.py` 接收 `pandas.DataFrame` 做量价计算，不发起网络请求。
- `scripts/daily_job.py` 是日常任务入口，`workflows/daily_job.py` 与 `workflows/wyckoff_funnel.py` 负责编排。
- 行情、LLM、通知和数据库 IO 集中在 `integrations/`、`agents/` 与 workflow 外层。

这使行情快照可以离线回放，回测和核心计算测试不必访问真实网络。分层并不意味着整个项目“IO 与计算完全物理隔绝”，而是核心引擎保持纯计算边界。

---

## 3. 配置与类型边界

`core/wyckoff_engine.py::FunnelConfig` 用 dataclass 提供核心阈值默认值；market-specific 和环境变量覆盖在配置 / workflow 层解析。代码仍存在有业务含义的常量，因此准确表述是“集中默认值并允许分层覆盖”，不是“代码中没有魔法数字”。

核心 Python 模块广泛使用类型注解，例如当前 SOS 检测签名为：

```python
def _detect_sos(
    df: pd.DataFrame,
    cfg: FunnelConfig,
    max_bias_200: float | None = None,
    code: str = "",
) -> float | None:
```

Python CI 当前依靠编译检查、Ruff 和 pytest，并没有启用 mypy / pyright 的全仓 strict type check。Web TypeScript 则通过 `tsc --noEmit` 执行 strict mode。

---

## 4. 容错降级不是统一 fail-open

| 场景 | 当前行为 |
|------|----------|
| A 股主行情源失败 | TickFlow → Tushare → Akshare → Baostock → Efinance 链式降级 |
| RAG 新闻拉取失败 | fail-open：记录错误并放行，主研报继续 |
| 已命中负面词后的语义二判失败 | fail-closed：保持否决；只有明确非负面才解除 |
| 合规简报模型失败 | 降级为本地模板 |
| Step4 缺少 Supabase 目标或 Telegram 通道 | 整个 Step4 阶段按设计返回 skipped，不继续生成决断 |

---

## 5. 向量化与逐标的编排并存

横截面排名等适合批量计算的步骤使用 Pandas 向量化，例如：

```python
rps_df["ret_fast"].rank(pct=True)
```

但全市场任务仍需要逐标的准备数据、运行单股结构判断和聚合结果，并通过线程 / 批次控制吞吐。不能据此声称“没有 per-stock loop”或保证约 4500 只股票固定在秒级完成；实际耗时取决于数据源、缓存、universe 和并发配置。

---

## 6. 存储与部署边界

- CLI 本地登录态、聊天日志、记忆和离线状态使用 SQLite / 本地文件。
- Web、GitHub Actions、共享信号、用户持仓与设置使用 Supabase；市场信号共享，portfolio/settings 按用户隔离。
- GitHub Actions 负责定时批处理，但 CLI 动态多阶段任务另有 `WorkflowExecutor`，不能概括为“项目没有任务引擎”。
- 项目保持单仓库；Web 侧已有独立的 Cloudflare Worker API、Cloudflare Queue（`wyckoff-agent-runs` + 死信队列）和 Vercel sandbox-bridge，但都是托管原语而非自建微服务集群。这不等于“只需 SQLite、无需远端数据库”。

---

## 7. 提交前质量门禁

Python 快速门禁：

```bash
.venv/bin/ruff check .
.venv/bin/ruff format --check .
.venv/bin/python scripts/quality_gate.py --check-functions
```

当前 GitHub CI 还包括全量 pytest、`scripts/quality_gate.py --ci`、TypeScript strict mode、Web tests 和相关 dry-run；它当前不执行 `pnpm build`。Python 套件只执行一次，由同一次 coverage-instrumented pytest 生成覆盖率 artifact，避免为了统计覆盖率重复运行。按仓库开发规则，完整本地 / release gate 还应运行 Web production build。测试不得读取本机 `.env` 凭证或访问真实网络；函数长度硬限制按代码层级由 quality gate 执行。
