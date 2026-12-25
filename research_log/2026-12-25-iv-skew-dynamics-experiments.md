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
