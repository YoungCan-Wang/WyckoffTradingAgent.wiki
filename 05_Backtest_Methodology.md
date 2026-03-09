# 05. 回测方法学（当前实现）

本文只描述当前仓库中 `scripts/backtest_runner.py` 的真实实现口径。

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

离场相关：
- `--exit-mode close_only|sltp`
- `--stop-loss`（如 `-5`）
- `--take-profit`（如 `10`）
- `--sltp-priority stop_first|take_first`

当前默认值（2026-03）：
- `--hold-days 15`
- `--exit-mode sltp`
- `--stop-loss -9`
- `--take-profit 0`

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

## 7) 命令示例

```bash
# 默认口径（当前：sltp -9 / tp=0）
python -m scripts.backtest_runner \
  --start 2025-09-01 --end 2026-03-03 \
  --hold-days 15 --top-n 3 --board all --sample-size 0 \
  --snapshot-dir data/funnel_snapshots/full_fetch_20260304_135807 \
  --exit-mode sltp --stop-loss -9 --take-profit 0 --sltp-priority stop_first \
  --output-dir analysis/backtest_current

# 历史对照口径（close_only）
python -m scripts.backtest_runner \
  --start 2025-09-01 --end 2026-03-03 \
  --hold-days 15 --top-n 3 --board all --sample-size 0 \
  --snapshot-dir data/funnel_snapshots/full_fetch_20260304_135807 \
  --exit-mode close_only --output-dir analysis/backtest_current_close_only
```
