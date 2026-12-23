# R001 Initial Experiment Design

- **Status:** Design draft; no backtest results yet
- **Created:** 2026-12-23
- **Research:** [R001](../research/001-research-question.md)
- **Hypotheses:** [IV skew](../hypotheses/001-implied-volatility-skew.md) · [Directional information](../hypotheses/002-directional-information.md)

## 1. Objective

Test whether Option6 volatility-surface information predicts subsequent U.S. equity returns, with special attention to cases where option-market variables are unusual but conventional equity-market variables remain ordinary.

## 2. First-pass candidate signals

Keep each signal separate in the first round:

1. Slope/skew level: `opt6_slopeinf`, subject to sign and unit verification.
2. Slope extremeness: `opt6_slopepctile`.
3. Slope change: time-series change in a verified slope field.
4. Slope deviation from baseline: current slope relative to `opt6_slopeavg1m` or `opt6_slopeavg1y`.
5. Curvature/smile shape: `opt6_derivinf` and `opt6_vired`, tested separately.
6. ATM IV context: `opt6_30div`, `opt6_vimta3m`, and `opt6_ivpctile1m`.

Do not combine these into a composite before understanding their individual behaviour.

## 3. Initial forward-return horizons

Evaluate the underlying stock's forward returns over:
- 1 trading day
- 3 trading days
- 5 trading days
- 20 trading days

For each horizon, document the exact return convention and the BRAIN delay used. Ensure the predictor is available at the beginning of the return window.

## 4. Core conditional experiment

The central question is whether unusual option information appears before equity-market variables become unusual.

### Step A — Option signal condition

Define an unusually high or low option-surface observation using an ex-ante rule, such as a historical percentile or standardized deviation. Candidate field `opt6_slopepctile` may make this easier, but its semantics must first be verified.

### Step B — Ordinary equity condition

Define ordinary equity-market conditions using pre-specified historical ranges for:
- Recent underlying-stock return.
- Equity trading volume.
- Realized volatility.

Do not decide the ordinary range after looking at future returns. The exact windows and thresholds will be recorded before the first test.

### Step C — Forward outcome

Measure subsequent underlying-stock returns over 1, 3, 5, and 20 trading days. Examine both signed returns and absolute returns so that directional prediction is not confused with volatility prediction.

### Step D — Comparisons

Compare:
1. Full eligible universe.
2. Unusual option signal, regardless of equity conditions.
3. Unusual option signal while equity variables remain ordinary.
4. Equity-only baseline signals.
5. Option signal after controlling for or comparing against equity-only information.

The key question is whether the conditional option signal adds information.

## 5. Direction versus magnitude

Keep two objectives separate:

- **Directional predictability:** whether the signal forecasts the sign or cross-sectional ranking of future returns.
- **Magnitude / volatility predictability:** whether the signal forecasts absolute returns or future realized volatility.

A curvature or tail-risk measure may predict magnitude without predicting direction. Do not call that a directional Alpha.

## 6. Initial controls and robustness

Where available and appropriate, compare against:
- Recent returns / momentum.
- Short-term reversal.
- Realized volatility.
- Equity volume or liquidity.
- Market and sector effects.
- Earnings-related observations.

Check whether results survive reasonable changes in lookback windows and thresholds. Record all tested variants to avoid selective reporting.

## 7. Timing and look-ahead safeguards

- Confirm the predictor's availability at the Alpha evaluation timestamp.
- Do not use a future return or future realized volatility in the signal.
- Do not use forecast-fit fields until it is established that their current values do not include outcomes realized after the signal date.
- Check that any backfill does not carry stale option information too far forward.
- Check overlapping forward-return windows and their effect on inference.

## 8. First experiment sequence

1. Confirm field names and definitions in BRAIN Data Explorer.
2. Check field coverage and basic distribution.
3. Submit one simple Alpha for each candidate field or transformation.
4. Record the exact expression, settings, date, and simulation output.
5. Evaluate whether the signal is directional, magnitude-related, or neither.
6. Only then test the conditional “options abnormal / equities ordinary” design.
7. Add controls and robustness tests after the first-pass behaviour is understood.

## 9. Result log template

For each experiment, record:

- Experiment ID:
- Date:
- Hypothesis:
- Dataset / delay / universe:
- Field(s):
- Exact Alpha expression:
- Parameter choices and rationale:
- Signal direction expected:
- Forward-return horizon:
- Simulation settings:
- Sharpe / returns / turnover / drawdown / fitness (as available):
- Coverage / missing data:
- Comparison baseline:
- What the result supports:
- What the result does not establish:
- Failure modes / alternative explanations:
- Next decision:

## 10. Current status

No Alpha has been simulated under this design yet. The next action is field verification in the live BRAIN Data Explorer, not formula optimization.
