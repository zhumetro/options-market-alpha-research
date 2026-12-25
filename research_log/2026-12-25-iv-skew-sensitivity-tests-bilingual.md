# IV Skew Sensitivity Experiments — Bilingual Research Plan
# IV Skew 敏感性对照实验——中英文研究计划

- **Date / 日期:** 2026-12-25
- **Research thread / 研究主题:** R001-A — Implied-volatility skew and directional information / 隐含波动率偏斜与方向性信息
- **Platform / 平台:** WorldQuant BRAIN
- **Field / 数据字段:** `implied_volatility_mean_skew_30`
- **Status / 状态:** Planned — results intentionally left blank / 计划中——结果栏暂留空白

> This document specifies experiments that have not yet been run. Blank result fields are intentional. Do not interpret the proposed expressions as completed tests or established findings.
>
> 本文档记录尚待执行的实验设计。结果栏有意留空；下列表达式不代表实验已经完成，也不代表已经得到结论。

---

## 1. Research objective / 研究目标

**EN**

The previous exploratory tests suggest that the conditional signal
`if_else(ts_zscore(implied_volatility_mean_skew_30,60)>1, rank(-ts_delta(implied_volatility_mean_skew_30,20)), 0)`
deserves further examination. Its displayed aggregate summary was more promising than the positive-change variant, but important IS checks failed and annual results were inconsistent.

The next step is not to optimize parameters by selecting the best historical result. It is to conduct two pre-defined sensitivity comparisons:

1. Does the extremeness threshold used to define a high-skew state change the signal's behavior?
2. Does the horizon used to measure skew decline change the signal's behavior?

**中文**

前期探索实验中，以下条件信号值得继续检查：

`if_else(ts_zscore(implied_volatility_mean_skew_30,60)>1, rank(-ts_delta(implied_volatility_mean_skew_30,20)), 0)`

它的汇总表现比偏斜变化为正的版本更有观察价值，但重要的 IS 检验未通过，年度表现也不稳定。

下一步不是从历史结果中挑选表现最好的参数，而是预先设定两组敏感性对照实验：

1. 用来定义“高偏斜状态”的异常程度门槛，是否会改变信号表现？
2. 用来衡量偏斜下降的观察周期，是否会改变信号表现？

## 2. Common experimental controls / 共同实验控制条件

**EN**

Keep the simulation configuration identical across each comparison. The prior research log records the visible universe as USA / TOP3000 and Delay 1. Confirm the remaining settings in BRAIN before running; do not assume an unrecorded dataset or neutralization setting.

The field name must be used exactly as written below. Do not use the shorthand variable `skew`, which BRAIN previously reported as an unknown variable.

For a fair comparison, change only the parameter specified in each experiment group. Record the selected result view (TRAIN / TEST / IS / OS) and keep aggregate metrics separate from the platform's IS Testing Status.

**中文**

每组对照实验都应保持模拟配置一致。此前研究记录中可确认的可见设置为 USA / TOP3000、Delay 1。运行前请在 BRAIN 中再次确认其他设置；不要自行假定此前没有明确记录的数据集或中性化设置。

必须使用下文中的完整字段名。不要使用简写变量 `skew`，此前 BRAIN 曾将其识别为未知变量。

为了保证可比性，每组实验只改变该组指定的参数。记录结果页面所选择的区间（TRAIN / TEST / IS / OS），并将汇总指标与平台的 IS Testing Status 分开记录。

---

## 3. Experiment A — Vary the high-skew threshold
## 实验 A——改变高偏斜状态的异常程度门槛

### 3.1 Question and hypothesis / 研究问题与假设

**EN**

Question: When the 60-day z-score of the skew field is unusually high, does the subsequent signal based on a decline in skew behave differently at different thresholds?

Working hypothesis: A stricter threshold may isolate more unusual skew states, but it may also reduce the number of eligible observations. The relationship between threshold strictness and performance is unknown and must be tested.

**中文**

研究问题：当偏斜字段的 60 日 Z-score 处于较高水平时，采用不同异常门槛筛选样本，基于偏斜下降构建的后续信号是否会呈现不同表现？

工作假设：更严格的门槛可能筛选出更异常的偏斜状态，但也可能减少符合条件的样本数量。门槛严格程度与策略表现之间的关系目前未知，需要通过实验验证。

### 3.2 Variables held constant / 固定变量

- Z-score lookback / Z-score 观察窗口：60 days / 60 日
- Skew-change horizon / 偏斜变化周期：20 days / 20 日
- Signal direction / 信号方向：negative skew change / 偏斜变化取负方向
- Only the threshold changes / 仅改变异常门槛

### 3.3 Expressions to test / 待测试表达式

**A1 — Threshold 0.5 / 门槛 0.5**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>0.5,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

**A2 — Threshold 1.0 / 门槛 1.0**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

**A3 — Threshold 1.5 / 门槛 1.5**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1.5,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

**A4 — Threshold 2.0 / 门槛 2.0**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>2,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

### 3.4 Result record / 实验结果记录

Fill one block for each run. Leave it blank until the corresponding simulation is completed.

每次运行后填写对应记录；实验完成前保持空白。

| Metric / 指标 | A1: 0.5 | A2: 1.0 | A3: 1.5 | A4: 2.0 |
|---|---|---|---|---|
| Alpha ID / Alpha 编号 |  |  |  |  |
| Run date / 运行日期 |  |  |  |  |
| Selected view / 结果区间 |  |  |  |  |
| Sharpe / 夏普 |  |  |  |  |
| Returns / 收益率 |  |  |  |  |
| Fitness / Fitness |  |  |  |  |
| Turnover / 换手率 |  |  |  |  |
| Drawdown / 回撤 |  |  |  |  |
| Margin / 每单位换手收益 |  |  |  |  |
| IS Sharpe status / IS 夏普状态 |  |  |  |  |
| IS Fitness status / IS Fitness 状态 |  |  |  |  |
| Other IS checks / 其他 IS 检验 |  |  |  |  |

**Annual results / 年度结果**

| Year / 年份 | A1 Sharpe / Returns | A2 Sharpe / Returns | A3 Sharpe / Returns | A4 Sharpe / Returns |
|---|---|---|---|---|
| 2019 |  |  |  |  |
| 2020 |  |  |  |  |
| 2021 |  |  |  |  |
| 2022 |  |  |  |  |
| 2023 |  |  |  |  |

**Interpretation / 结果解释**

- EN: Which threshold, if any, gives a more stable result? Does a stricter threshold reduce the number of active observations or materially change turnover?
- 中文：如果存在表现更稳定的门槛，是哪一个？门槛提高后，信号有效样本是否减少？换手率是否发生明显变化？

**Notes / 备注：**

- EN: Record all runs, including weak or failed results. Do not report only the best threshold.
- 中文：所有实验结果都应记录，包括表现较差或未通过检验的结果，不应只展示最好的门槛。

---

## 4. Experiment B — Vary the skew-change horizon
## 实验 B——改变偏斜变化的观察周期

### 4.1 Question and hypothesis / 研究问题与假设

**EN**

Question: Conditional on the skew field having a 60-day z-score above 1, does measuring its decline over different horizons change the directional signal?

Working hypothesis: A shorter horizon may capture faster repricing, while a longer horizon may capture a more persistent adjustment. Either may be noisy or ineffective; the data must decide.

**中文**

研究问题：在偏斜字段的 60 日 Z-score 大于 1 的条件下，采用不同时间窗口衡量偏斜下降，是否会改变方向信号的表现？

工作假设：较短周期可能捕捉更快速的风险重新定价，较长周期可能捕捉持续时间更长的调整。但两者都可能存在噪声或无效的情况，最终应由实验结果判断。

### 4.2 Variables held constant / 固定变量

- Z-score lookback / Z-score 观察窗口：60 days / 60 日
- High-skew threshold / 高偏斜门槛：1.0
- Signal direction / 信号方向：negative skew change / 偏斜变化取负方向
- Only the change horizon changes / 仅改变偏斜变化周期

### 4.3 Expressions to test / 待测试表达式

**B1 — 5-day change / 5 日变化**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,5)),
    0
)
```

**B2 — 10-day change / 10 日变化**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,10)),
    0
)
```

**B3 — 20-day change / 20 日变化**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,20)),
    0
)
```

**B4 — 40-day change / 40 日变化**

```text
if_else(
    ts_zscore(implied_volatility_mean_skew_30,60)>1,
    rank(-ts_delta(implied_volatility_mean_skew_30,40)),
    0
)
```

The 20-day version corresponds to the previously recorded S3 experiment. If its settings and selected result period are identical, reference the existing S3 record rather than treating it as a new independent result. Re-run it only if needed to ensure comparability.

20 日版本对应此前记录的 S3 实验。如果其模拟设置和所选结果区间完全一致，应引用已有 S3 记录，不要将其误记为一项全新的独立结果。只有在需要确保可比性时才重新运行。

### 4.4 Result record / 实验结果记录

| Metric / 指标 | B1: 5d | B2: 10d | B3: 20d (S3) | B4: 40d |
|---|---|---|---|---|
| Alpha ID / Alpha 编号 |  |  | See S3 record; ID to be added / 见 S3 记录，编号待补 |  |
| Run date / 运行日期 |  |  | Previously recorded; exact date to confirm / 此前已有记录，具体日期待核实 |  |
| Selected view / 结果区间 |  |  | To verify / 待核实 |  |
| Sharpe / 夏普 |  |  | 1.24 (recorded summary; view to verify) |  |
| Returns / 收益率 |  |  | 5.00% (recorded summary; view to verify) |  |
| Fitness / Fitness |  |  | 0.38 (recorded summary; view to verify) |  |
| Turnover / 换手率 |  |  | 53.02% (recorded summary; view to verify) |  |
| Drawdown / 回撤 |  |  | 2.91% (recorded summary; view to verify) |  |
| Margin / 每单位换手收益 |  |  | 1.89 bps (recorded summary; view to verify) |  |
| IS Sharpe status / IS 夏普状态 |  |  | FAIL (-0.14) |  |
| IS Fitness status / IS Fitness 状态 |  |  | FAIL (-0.02) |  |
| Other IS checks / 其他 IS 检验 |  |  | Weight concentration FAIL; Sub-universe FAIL; self-correlation pending |  |

**Annual results / 年度结果**

| Year / 年份 | B1 Sharpe / Returns | B2 Sharpe / Returns | B3 Sharpe / Returns | B4 Sharpe / Returns |
|---|---|---|---|---|
| 2019 |  |  | 0.84 / 2.52% |  |
| 2020 |  |  | -0.05 / -0.28% |  |
| 2021 |  |  | -1.03 / -5.19% |  |
| 2022 |  |  | -1.07 / -5.26% |  |
| 2023 |  |  | 1.22 / 4.93% |  |

**Interpretation / 结果解释**

- EN: Does the signal appear to respond to short-term, medium-term, or longer-term changes in skew? Is any apparent improvement consistent across years and testing views?
- 中文：该信号更像是在捕捉短期、中期还是较长期的偏斜变化？某个周期看似改善时，这种改善是否在不同年份和测试区间中保持一致？

---

## 5. Comparison and conclusion template / 横向比较与结论模板

**Experiment A conclusion / 实验 A 结论**

- Best-supported threshold / 得到较充分支持的门槛：
- Evidence / 依据：
- Stability across years / 年度稳定性：
- IS status / IS 检验状态：
- Limitations / 局限性：

**Experiment B conclusion / 实验 B 结论**

- Best-supported horizon / 得到较充分支持的周期：
- Evidence / 依据：
- Stability across years / 年度稳定性：
- IS status / IS 检验状态：
- Limitations / 局限性：

**Overall conclusion / 总体结论**

- EN: State whether the evidence supports the hypothesis, rejects it, or remains inconclusive. Distinguish exploratory aggregate performance from successful IS validation. Avoid causal claims.
- 中文：说明现有证据是支持假设、否定假设，还是仍无法得出结论。必须区分探索性汇总表现与 IS 验证是否通过，不要将相关性或回测表现写成因果结论。

## 6. Reporting checklist / 实验记录清单

For every run, record / 每次运行均需记录：

- [ ] Exact Fast Expression / 完整 Fast Expression 表达式
- [ ] Dataset, region, universe, delay, neutralization and other settings / 数据集、地区、股票池、Delay、中性化及其他设置
- [ ] Run date and Alpha ID / 运行日期和 Alpha 编号
- [ ] Selected result view: TRAIN / TEST / IS / OS / 所选结果区间
- [ ] Aggregate Sharpe, Returns, Fitness, Turnover, Drawdown and Margin / 汇总夏普、收益率、Fitness、换手率、回撤和 Margin
- [ ] Annual Sharpe and Returns / 年度夏普和收益率
- [ ] Full IS Testing Status, including PASS / FAIL / PENDING / 完整 IS 检验状态，包括通过、失败和待定项
- [ ] Notes on configuration differences or anomalies / 配置差异或异常情况备注

**Research integrity / 研究记录原则**

EN: Preserve unsuccessful experiments and report the actual platform status. Do not select a parameter solely because it produces the highest historical Sharpe. The purpose of these comparisons is to understand sensitivity and robustness, not to manufacture a passing result.

中文：保留失败实验，并如实记录平台检验状态。不能仅仅因为某个参数产生了最高的历史夏普就选择它。对照实验的目的是理解信号对参数的敏感性和稳健性，而不是为了制造一个通过测试的结果。
