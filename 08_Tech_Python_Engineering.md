# 08. Python 工程实践与项目设计

本项目虽然是量化投资工具，但从底层开始采用了现代 Python 工程化的严谨设计，而不是“想到哪写到哪”的数据分析脚本。这里专门总结系统中所使用的工程设计思想，供后续参与者参考。

---

## 1) 强类型注解（Type Hints）
Python 本是鸭子类型（动态类型），但在 `core` 和 `scripts` 的核心模块里，我们开启了**全面且严格的类型推断**。

- **`mypy` 友好**：你会在大部分函数头看到诸如 `def detect_sos(df: pd.DataFrame, cfg: FunnelConfig) -> float | None:` 的签名。
- **好处**：极大地降低了 DataFrame 处理中“该值是 NaN 还是 None”这种隐性 Bug。当配合现代 IDE (如 VSCode / Cursor) 时，鼠标悬停即可获得全备文档与字段补全。

## 2) 面向对象与配置分离
- **`FunnelConfig`** (`core/wyckoff_engine.py`) 采用 `dataclasses`（而不是字典或魔法数字）。它让大盘水温监控系统可以在运行前，通过修改对象的属性来动态干预全局阈值。
- 它甚至支持“注入补丁”的概念。我们不硬编码参数，只暴露变量配置项，做到计算逻辑与阈值的完美脱钩。

## 3) 扁平化的架构边界（KISS 原则）
系统严格遵循 Keep It Simple, Stupid 理念，不使用复杂的微服务、消息队列以防过度工程。
- **只用纯 Python 计算引擎**：`wyckoff_engine.py` 层里**没有任何网络 IO**（不查接口，不发消息）。引擎它只认 `pandas.DataFrame`，只负责做数学和逻辑运算。
- **IO 独立外壳**：`wyckoff_funnel.py` 这种入口层才负责使用 `akshare` 或 `tushare` 调用网络，把下载的数据传给引擎。
- **好处**：因为计算和 I/O 完全解耦，这套系统才做到了**超快速地回测与断点本地回放（Snapshot Replay）**。

## 4) 容错与优雅降级（Graceful Degradation）
作为金融定时任务，系统非常看重**鲁棒性**。不因为一个次要模块的故障而拖垮核心作业链：
- 取数降级链：单支股票 `tushare` 如果取数崩了或者没权限，自动向 `akshare`，再向 `baostock`、`efinance` 降级切换。
- LLM RAG 防雷熔断：Tavily 这个新闻引擎如果崩溃发神经，系统会在记录 Warning 之后自动跳过，保证大模型仍然能收到脱水候选股输出研报。而不是因为获取负面新闻失败就导致今天彻底没有报表看。

## 5) 数据抽象与防穿透
- 引擎不会直接写死 `_highest(df['high'])`，所有的排序与预处理在进入通道之前通过 `_sorted_if_needed(df)` 完成一致性校验。
- Pandas 操作时高度注意对原有数据的非突变性。

## 6) Vectorized 向量化替代 For 循环
尽管个股的切片探测里有无法避免的循环迭代逻辑，但凡是涉及整张横向对比（例如 RPS 全市场排名打分 `rps_df["ret_fast"].rank()`），均全面利用 Pandas 向量化处理来缩短耗时，使得千只股票每日扫描可以在秒级完成。
