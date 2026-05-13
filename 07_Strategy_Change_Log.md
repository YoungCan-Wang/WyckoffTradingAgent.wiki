# 策略变更记录

**核心问题**：不同时间跑出来的胜率、命中数、AI 结论不能直接横比。本篇解释为什么。

产品 CHANGELOG 见 [CHANGELOG.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/CHANGELOG.md)，当前策略细节见 [README_STRATEGY.md](https://github.com/YoungCan-Wang/WyckoffTradingAgent/blob/main/README_STRATEGY.md)。

---

## 1. 策略演进主线

### v3.x — 对话式 Agent 时代

- Web + CLI 读盘室成为主入口，用户用自然语言触发所有功能
- 形态复盘、信号确认池等结果强调可解释性
- 合规版简报与主研报分离
- 港股 / 美股漏斗进入独立 workflow，股票池元数据由 `data/market_universes/*.json` 维护

### v2.1 — 修复可靠性

- 修复 RPS 计算、供需摘要、markup 检测等影响结果的 bug
- 新增持仓健康诊断
- 回测开始输出完整风险指标（回撤、VaR、CVaR、连亏）

### v2.0 — 前后台分离

- 漏斗和研报改为 Actions 后台执行
- 新增形态复盘表，连接"入选了谁"和"后续涨跌"

### v1.9 — 三阵营研报

- AI 研报从二分法升级为三阵营（逻辑破产 / 储备 / 起跳板）
- 左侧结构（潜伏、吸筹、地量、护盘）获得独立通道

---

## 2. 什么会破坏可比性

以下任一项变化，两次回测结果就不能放在一起比较：

| 类别 | 举例 |
|------|------|
| 股票池 | 主板/创业板切换、市值和流动性阈值变化 |
| 数据窗口 | 240 天 vs 320 天 |
| L2 通道 | 主升 / 点火 / 潜伏等的阈值或放行逻辑变了 |
| L3 板块 | 板块强度公式、轮动状态加权变了 |
| L4 触发 | Spring / SOS / LPS / EVR 的量价阈值变了 |
| AI 输入 | 喂给模型的特征切片内容变了 |
| 退出逻辑 | 持有期、止损止盈、移动止损、入场价口径 |
| 数据质量 | 是否剔除复权异常、极端跳变等问题 K 线 |

---

## 3. 做对比实验时必须记录的字段

```
code_version / commit hash
snapshot_id
trade_date_range
universe（股票池范围）
hold_days
exit_mode
stop_loss / take_profit
top_n
sample_size
win_rate / avg_ret / sharpe / max_drawdown / VaR95 / CVaR95
```

如果没有这些信息，就不要把两次结果放在一张表里。那不是对比，是凑故事。
