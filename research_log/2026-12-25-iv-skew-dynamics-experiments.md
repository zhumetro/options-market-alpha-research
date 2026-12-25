# Research Log — 2026-12-25: IV Skew Dynamics

- **Date:** 2026-12-25
- **Research thread:** R001-A / implied-volatility skew
- **Platform:** WorldQuant BRAIN
- **Universe shown in the simulation:** USA / TOP3000
- **Delay:** 1
- **Field under study:** `implied_volatility_mean_skew_30`
- **Purpose:** Record the first exploratory tests of skew level and skew dynamics. These are preliminary platform backtests, not evidence of a causal mechanism or a validated trading strategy.

## 1. Research question

Does the level of implied-volatility skew, or the way that skew changes over time, contain information about subsequent cross-sectional U.S. equity returns?

The current line of inquiry is narrower:

> When the skew measure is unusually high relative to its own recent history, does a subsequent decline in that measure carry directional information about the underlying equities?

This is an empirical hypothesis. A high skew value or a decline in skew must not automatically be interpreted as bearish or bullish without confirming the field's sign convention and testing the relationship.

## 2. Initial field-level baseline

### Experiment S0 — Cross-sectional skew level

```text
rank(implied_volatility_mean_skew_30)
```

Previously recorded result:

| Metric | Result |
|---|---:|
| TEST Sharpe | 1.29 |
| TEST Returns | 7.11% |
| TEST Fitness | 0.45 |
| TEST Turnover | 57.81% |
| TEST Drawdown | 4.28% |

Annual Sharpe / Returns:

| Year | Sharpe | Returns |
|---|---:|---:|
| 2019 | 1.47 | 4.91% |
| 2020 | -1.34 | -11.09% |
| 2021 | 1.08 | 14.83% |
| 2022 | 1.58 | 14.82% |
| 2023 | 1.25 | 6.91% |

Recorded IS Testing Status: Sharpe 0.72 (FAIL), Fitness 0.26 (FAIL), weight concentration (FAIL); Turnover, Sub-universe, and Competition checks passed; self-correlation was pending.

Interpretation: the aggregate TEST result was positive, but the IS checks did not pass. The year-to-year variation, especially the negative 2020 result, means the aggregate statistic alone is insufficient.

## 3. Skew extremeness: time-series z-score

### Experiment S1 — Relative skew level

```text
rank(ts_zscore(implied_volatility_mean_skew_30,60))
```

Recorded simulation summary:

| Metric | Result |
|---|---:|
| Sharpe | -0.31 |
| Returns | -1.09% |
| Fitness | -0.04 |
| Turnover | 60.89% |
| Drawdown | 4.39% |
| Margin | -0.36 bps |

Annual Sharpe:

| Year | Sharpe |
|---|---:|
| 2019 | 1.32 |
| 2020 | -0.03 |
| 2021 | -1.30 |
| 2022 | -1.01 |
| 2023 | -0.42 |

Recorded IS Testing Status included Sharpe -0.48 below the 1.25 cutoff and Fitness -0.09 below the 1.0 cutoff; weight concentration also failed. Self-correlation was pending.

Preliminary interpretation: simply ranking stocks by the 60-day time-series z-score of this field did not produce a positive result in this run.

## 4. Conditional skew-dynamics tests

The next tests condition on the skew measure being above its 60-day time-series mean by more than one standard deviation. Within that condition, the cross-sectional rank of the change in skew is used as the signal.

### Experiment S2 — High skew, positive 20-day change

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

Recorded summary:

| Metric | Result |
|---|---:|
| Sharpe | 0.63 |
| Returns | 2.03% |
| Fitness | 0.12 |
| Turnover | 56.16% |
| Drawdown | 1.81% |
| Margin | 0.72 bps |

The available screenshot showed the IS Testing Status reporting Sharpe -0.40 below the 1.25 cutoff and Fitness -0.06 below the 1.0 cutoff; weight concentration failed and self-correlation was pending. The summary period and the IS status are distinct views and should not be conflated.

### Experiment S3 — High skew, negative 20-day change

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

Recorded summary:

| Metric | Result |
|---|---:|
| Sharpe | 1.24 |
| Returns | 5.00% |
| Fitness | 0.38 |
| Turnover | 53.02% |
| Drawdown | 2.91% |
| Margin | 1.89 bps |

Annual results shown:

| Year | Sharpe | Returns |
|---|---:|---:|
| 2019 | 0.84 | 2.52% |
| 2020 | -0.05 | -0.28% |
| 2021 | -1.03 | -5.19% |
| 2022 | -1.07 | -5.26% |
| 2023 | 1.22 | 4.93% |

The available IS Testing Status showed Sharpe -0.14 below the 1.25 cutoff and Fitness -0.02 below the 1.0 cutoff; weight concentration was reported above its cutoff on 2022-01-25, Sub-universe Sharpe was -0.57 below the -0.06 cutoff, and self-correlation was pending.

Preliminary interpretation: reversing the sign of the 20-day change improved the displayed aggregate summary relative to S2. However, the annual table shows weak/negative results in 2020–2022, and the IS checks failed. This is a candidate pattern for further investigation, not a validated Alpha.

## 5. Current observations

1. The cross-sectional level of the field and its time-series extremeness are not equivalent signals; the z-score formulation performed poorly in the recorded run.
2. In the high-skew condition, the sign of the 20-day change materially changed the displayed result.
3. The negative-change formulation had the strongest displayed aggregate summary among S1–S3, but its IS checks and annual consistency remain problematic.
4. These tests do not establish that skew decline is inherently bullish. The economic interpretation depends on the field's precise definition, sign convention, and construction.
5. Repeated parameter searches create selection risk. The next tests should be treated as a pre-defined sensitivity analysis, not as an invitation to select only the best-looking result.

## 6. Next experiment matrix

Use the same BRAIN simulation settings and keep all other parameters unchanged.

### A. Vary the high-skew threshold

Keep the 60-day z-score window and 20-day change window fixed. Test:

- Threshold 0.5
- Threshold 1.0
- Threshold 1.5
- Threshold 2.0

Expression template:

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>THRESHOLD,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

### B. Vary the skew-change horizon

Keep the threshold at 1.0 and the z-score window at 60 days. Test change windows:

- 5 days
- 10 days
- 20 days
- 40 days

Expression template:

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,WINDOW)),
    0
)
```

The 20-day version is already represented by S3, so only the other three horizons require new runs if settings and data are identical.

## 7. Reporting protocol for subsequent runs

For each experiment, preserve:
- Exact Fast Expression.
- Dataset, region, universe, delay, neutralization, and other simulation settings.
- The period selected for Aggregate Data (TRAIN / TEST / IS / OS).
- Aggregate Sharpe, Turnover, Fitness, Returns, Drawdown, and Margin.
- Annual Sharpe and Returns where available.
- IS Testing Status pass/fail/pending details, recorded separately from the aggregate summary.
- Date of the run and any relevant changes in settings.

Do not describe a result as passing merely because its aggregate Sharpe is near or above a threshold. Record the platform's actual test status.

## 8. Current conclusion

The initial tests suggest that conditional changes in the IV-skew field may be more informative than a simple time-series z-score of its level. The high-skew / negative-20-day-change variant produced the strongest displayed aggregate summary in this small set, but failed important IS checks and showed weak annual performance in several years.

**Conclusion remains provisional.** Further threshold and horizon sensitivity tests, field-definition verification, and robustness checks are required before making any claim of directional predictability.

---

# 中文版本：IV Skew 初步实验记录

- **日期：** 2026-12-25
- **研究主题：** R001-A / 隐含波动率偏斜
- **平台：** WorldQuant BRAIN
- **模拟中显示的股票池：** USA / TOP3000
- **Delay：** 1
- **研究字段：** `implied_volatility_mean_skew_30`
- **目的：** 记录关于偏斜水平及其动态变化的第一轮探索性实验。这些结果是平台上的初步回测，不构成因果机制的证据，也不代表策略已经得到验证。

## 1. 研究问题

隐含波动率偏斜（IV Skew）的水平，或者它随时间变化的方式，是否包含关于美国股票未来横截面收益的信息？

我们目前关注一个更具体的问题：

> 当偏斜指标相对于自身近期历史水平处于异常高位时，随后该指标的下降，是否包含关于相关股票未来方向的信息？

这仍然是一个需要实证检验的假设。在确认字段的正负方向定义并完成测试之前，不能仅凭偏斜值较高或偏斜下降，就直接将其解释为看涨或看跌信号。

## 2. 初始字段水平基准实验

### 实验 S0——偏斜字段的横截面水平

```text
rank(implied_volatility_mean_skew_30)
```

此前记录的结果：

| 指标 | 结果 |
|---|---:|
| TEST Sharpe | 1.29 |
| TEST Returns | 7.11% |
| TEST Fitness | 0.45 |
| TEST Turnover | 57.81% |
| TEST Drawdown | 4.28% |

年度 Sharpe / Returns：

| 年份 | Sharpe | Returns |
|---|---:|---:|
| 2019 | 1.47 | 4.91% |
| 2020 | -1.34 | -11.09% |
| 2021 | 1.08 | 14.83% |
| 2022 | 1.58 | 14.82% |
| 2023 | 1.25 | 6.91% |

此前记录的 IS Testing Status：Sharpe 0.72（FAIL），Fitness 0.26（FAIL），持仓权重集中度（FAIL）；Turnover、Sub-universe 和 Competition 检验通过；Self-correlation 当时仍为待定。

**初步解释：** 汇总 TEST 结果为正，但 IS 检验并未通过。年度表现存在明显差异，尤其是 2020 年为负值，因此不能仅凭汇总指标判断信号有效。

## 3. 偏斜异常程度：时间序列 Z-score

### 实验 S1——相对偏斜水平

```text
rank(ts_zscore(implied_volatility_mean_skew_30,60))
```

此前记录的模拟汇总结果：

| 指标 | 结果 |
|---|---:|
| Sharpe | -0.31 |
| Returns | -1.09% |
| Fitness | -0.04 |
| Turnover | 60.89% |
| Drawdown | 4.39% |
| Margin | -0.36 bps |

年度 Sharpe：

| 年份 | Sharpe |
|---|---:|
| 2019 | 1.32 |
| 2020 | -0.03 |
| 2021 | -1.30 |
| 2022 | -1.01 |
| 2023 | -0.42 |

此前记录的 IS Testing Status：Sharpe -0.48，低于 1.25 的门槛；Fitness -0.09，低于 1.0 的门槛；持仓权重集中度检验也未通过；Self-correlation 当时仍为待定。

**初步解释：** 在这次实验中，仅仅根据该字段的 60 日时间序列 Z-score 对股票进行排序，没有得到正向结果。

## 4. 条件性偏斜动态实验

接下来的实验增加了一个条件：偏斜指标的 60 日时间序列 Z-score 必须高于 1，也就是相对于其近期均值高出一个标准差以上。在满足该条件的股票中，再使用偏斜变化值的横截面排名构建信号。

### 实验 S2——高偏斜、20 日变化为正

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

此前记录的汇总结果：

| 指标 | 结果 |
|---|---:|
| Sharpe | 0.63 |
| Returns | 2.03% |
| Fitness | 0.12 |
| Turnover | 56.16% |
| Drawdown | 1.81% |
| Margin | 0.72 bps |

此前可见截图中的 IS Testing Status：Sharpe -0.40，低于 1.25 的门槛；Fitness -0.06，低于 1.0 的门槛；持仓权重集中度检验未通过；Self-correlation 为待定。

需要注意，汇总指标所对应的时间区间与 IS Testing Status 是不同的结果视图，不能混为一谈。

### 实验 S3——高偏斜、20 日变化为负

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

此前记录的汇总结果：

| 指标 | 结果 |
|---|---:|
| Sharpe | 1.24 |
| Returns | 5.00% |
| Fitness | 0.38 |
| Turnover | 53.02% |
| Drawdown | 2.91% |
| Margin | 1.89 bps |

截图中显示的年度结果：

| 年份 | Sharpe | Returns |
|---|---:|---:|
| 2019 | 0.84 | 2.52% |
| 2020 | -0.05 | -0.28% |
| 2021 | -1.03 | -5.19% |
| 2022 | -1.07 | -5.26% |
| 2023 | 1.22 | 4.93% |

此前可见的 IS Testing Status：Sharpe -0.14，低于 1.25 的门槛；Fitness -0.02，低于 1.0 的门槛；2022-01-25 的持仓权重集中度超过限制；Sub-universe Sharpe 为 -0.57，低于 -0.06 的门槛；Self-correlation 为待定。

**初步解释：** 与 S2 相比，将 20 日变化的符号反转后，显示的汇总结果有所改善。但是，年度表显示 2020—2022 年表现较弱或为负，且 IS 检验未通过。因此，这只是值得进一步研究的候选模式，并不是已经验证的 Alpha。

## 5. 当前观察

1. 字段的横截面水平与它相对于自身历史的异常程度并不是同一种信号；此前记录的 Z-score 排序实验表现较差。
2. 在高偏斜条件下，20 日变化的正负方向会明显改变显示的实验结果。
3. 在 S1—S3 这几组实验中，偏斜负向变化的表达式具有更好的汇总表现，但其 IS 检验和年度稳定性仍存在问题。
4. 这些实验并不能证明偏斜下降天然意味着看涨。经济含义取决于字段的精确定义、正负方向约定以及具体构造方式。
5. 反复搜索参数会产生选择偏差风险。下一步应当把实验视为预先设定的敏感性分析，而不是只挑选历史表现最好看的结果。

## 6. 下一步对照实验设计

使用相同的 BRAIN 模拟设置，并保持其他参数不变。

### A. 改变高偏斜状态的异常程度门槛

固定 60 日 Z-score 窗口和 20 日变化窗口，测试以下门槛：

- 0.5
- 1.0
- 1.5
- 2.0

表达式模板：

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>THRESHOLD,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

### B. 改变偏斜变化的观察周期

固定异常门槛为 1.0，Z-score 窗口为 60 日，测试以下变化周期：

- 5 日
- 10 日
- 20 日
- 40 日

表达式模板：

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,WINDOW)),
    0
)
```

20 日版本已经由 S3 实验覆盖。如果模拟设置和数据完全一致，后续只需要新增其他三个周期的实验；不要把已有的 20 日结果误认为一项全新的独立实验。

## 7. 后续实验记录规范

每次实验都应保留：

- 完整的 Fast Expression 表达式。
- 数据集、地区、股票池、Delay、中性化及其他模拟设置。
- Aggregate Data 当前选择的结果区间（TRAIN / TEST / IS / OS）。
- 汇总 Sharpe、Turnover、Fitness、Returns、Drawdown 和 Margin。
- 如有年度数据，记录年度 Sharpe 和 Returns。
- 单独记录 IS Testing Status 的通过、失败和待定项目，不要与汇总结果混淆。
- 实验运行日期，以及任何相关设置变更。

不能仅仅因为汇总 Sharpe 接近或超过某个门槛，就将实验描述为通过。应当记录平台实际给出的检验状态。

## 8. 当前结论

初步实验提示，相比于简单地使用 IV Skew 字段水平的时间序列 Z-score，加入条件限制后观察该字段的变化，可能更值得进一步研究。

在目前这几组实验中，“高偏斜 + 20 日负向变化”版本的显示汇总结果最好，但它仍未通过重要的 IS 检验，而且多个年份的表现较弱。

**当前结论仍然是暂定的。** 在对方向预测能力作出任何判断之前，还需要进一步完成异常门槛和观察周期的敏感性实验、核实字段定义，并开展稳健性检验。
