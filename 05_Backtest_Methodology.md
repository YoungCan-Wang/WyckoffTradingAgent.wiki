# 05. 回测方法学

本文解释回测方法和可比性。当前默认值与定时网格以主仓库 `scripts/backtest_runner.py`、`.github/workflows/backtest_grid.yml` 为准。

---

## 1) 目标与边界

目标：快速验证“策略方向是否有效”，而非替代实盘成交仿真。

默认边界：
- 日线级别回放
- 不模拟盘口深度、滑点、涨跌停排队成交
- 市值/行业映射使用当前截面（存在偏差，见第 6 节）

---

## 2) 关键参数

- `--start / --end`：回测区间
- `--hold-days`：持有交易日数
- `--top-n`：每日最多纳入样本的股票数
- `--sample-size`：股票池采样数量（0 表示全量）
- `--snapshot-dir`：快照目录
- `--regime-filter`：启用大盘水温仓位控制（研究参数，是否启用以具体命令为准）

离场相关：
- `--exit-mode close_only|sltp`
- `--stop-loss`（如 `-7`）
- `--take-profit`（如 `18`，设 `0` 表示不止盈）
- `--sltp-priority stop_first|take_first`

当前参考口径：
- `scripts/backtest_runner.py` 默认 `--hold-days 30`
- `backtest_grid.yml` 定时矩阵为 `hold_days=[5,10,15] × stop_loss=[-6,-7,-8] × take_profit=[0,18]`
- `scripts/param_sensitivity.py` 研究矩阵默认 `hold_days=[15,30,45,60]`

---

## 3) 两种离场口径

### A. `close_only`（历史口径）
- 仅按持有天数离场
- 到 `hold_days` 对应锚点交易日后，按锚点日（或其后首个可得日）收盘价离场
- 适合做“策略方向”与历史口径对比

### B. `sltp`
- 在 `(signal_date, exit_anchor_date]` 的市场交易日窗口内检查止盈止损
- 若命中阈值则当日按阈值价离场
- 若窗口内未触发，按锚点日（或锚点日前最近可得日）收盘离场

同日同时触发时由 `--sltp-priority` 决定先后。

---

## 4) 风险统计（summary 内默认输出）

- `最大回撤(逐笔复利)`：按逐笔收益串接净值曲线后的峰谷回撤
- `VaR95(单笔收益)`：收益分布 5% 分位
- `CVaR95(最差5%均值)`：所有 `ret <= VaR95` 的条件均值
- `最长连续亏损笔数`：连续 `ret < 0` 的最长长度

## 5) 推荐对比方式（避免误判）

做参数平原验证时，建议固定以下条件：
- 固定同一份 snapshot
- 固定同一 `exit_mode`
- 固定 `top_n` 与 `sample-size`
- 仅改变一个维度（例如只改 `hold_days`）

否则结果可能因口径变化而不可比。

---

## 6) 当前已知偏差（必须阅读）

### Look-ahead Bias
市值和行业映射使用当前截面，历史阶段可能被“偷看答案”。

### Survivorship Bias
股票池主要由当前仍在样本中的标的构成，可能高估历史可交易性。

因此：
- 该回测用于“参数方向验证”是有效的
- 用于“实盘绝对收益承诺”是不充分的

---

## 7) 大盘水温仓位控制（v2.1 新增）

`--regime-filter` 启用后，每日选出候选股后根据当日大盘水温裁剪实际开仓数量：

| 水温 | 仓位比例 | 行为 |
|------|---------|------|
| NEUTRAL | 100% | 满额选 TopN |
| RISK_ON / PANIC_REPAIR | 50% | 只选 TopN 的前半 |
| RISK_OFF | 30% | 只选前 30% |
| CRASH | 0% | 当日不开新仓 |

实测 2025-10 ~ 2026-04：NEUTRAL 期间平均收益 +1.17%，RISK_ON 期间 -1.54%，CRASH 期间 -3.2%。

详见 [09. 板块轮动与大盘水温](09_Finance_Sector_Rotation_Regime.md)。

---

## 8) 两阶段快照回测架构（GitHub Actions）

为解决 tushare API 的 IP 限制（最多 2 个）和频率限制（500 次/分钟），`Backtest Grid` workflow 采用两阶段设计：

| 阶段 | Job | Runner 数 | 网络调用 |
|------|-----|-----------|---------|
| Phase 1 | `fetch` | 1 个 | tushare 拉取全量 → 导出 `hist_full.csv.gz` + `benchmark_main.csv` 为 artifact |
| Phase 2 | `grid`（needs: fetch） | 18 个并行格 | 零网络请求 — 从 artifact 读快照 |
| Phase 3 | `notify`（needs: grid） | 1 个 | 汇总 18 格结果 → 飞书 webhook 通知 |

这样只有 1 个 IP 在 Phase 1 访问 tushare，并行回测 job 各自读本地快照，互不干扰。

---

## 9) 命令示例

```bash
# 示例：sltp 口径
python -m scripts.backtest_runner \
  --start 2025-10-01 --end 2026-04-03 \
  --hold-days 30 --top-n 3 --board all --sample-size 0 \
  --snapshot-dir data/funnel_snapshots/full_fetch_20260403 \
  --exit-mode sltp --stop-loss -7 --take-profit 0 --sltp-priority stop_first \
  --output-dir analysis/backtest_current

# 历史对照口径（close_only，无水温控制）
python -m scripts.backtest_runner \
  --start 2025-10-01 --end 2026-04-03 \
  --hold-days 30 --top-n 3 --board all --sample-size 0 \
  --snapshot-dir data/funnel_snapshots/full_fetch_20260403 \
  --exit-mode close_only --output-dir analysis/backtest_close_only
```
