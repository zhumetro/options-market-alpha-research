# Research 001 — Can Options Market Information Predict Future Equity Returns?

- **Research ID:** R001
- **Status:** Open question / hypothesis formation
- **Initiated:** 2026-12-23
- **Market scope:** U.S. equities and their listed options
- **Research environment:** WorldQuant BRAIN, subject to available Option6 fields

## 1. Research question

Can information embedded in the options market help predict subsequent returns of the underlying equities, especially information that may not yet be fully reflected in the stock price?

This question contains two separate claims that must not be conflated:

1. Options-market variables are statistically associated with future equity returns.
2. The association provides incremental, robust, and potentially useful predictive information beyond conventional equity-market variables.

Evidence for the first claim does not automatically establish the second.

## 2. Motivation

Options are priced instruments whose values depend on the underlying asset, strike, maturity, volatility expectations, and other market conditions. Differences in option prices across strikes and maturities may therefore reveal how market participants price different parts of the future return distribution.

The research asks whether these cross-sectional and time-varying patterns contain information about the direction or distribution of subsequent stock returns.

The motivation is a hypothesis, not proof that options markets lead stock markets or that option prices necessarily reveal informed trading.

## 3. Initial research branches

### R001-A — Implied-volatility skew and surface shape

Investigate whether the relative level and movement of implied volatility across strikes and maturities predicts subsequent underlying-equity returns.

Questions:
- Does put-side implied volatility differ systematically from call-side implied volatility at comparable moneyness and maturity?
- Does the level of skew contain information, or is the change in skew more informative?
- Is the relationship monotonic, nonlinear, or conditional on market regimes?
- Does the signal survive controls for recent stock returns, realized volatility, and broad market conditions?

### R001-B — Directional information

Investigate whether option-market variables that distinguish upside-related from downside-related pricing or activity contain information about future equity-return direction.

Questions:
- Do relative put/call measures contain directional information?
- Can changes in option-implied distribution shape distinguish downside concern from upside demand?
- If trading-activity fields are available, do they add information beyond prices and implied volatility?
- Are any apparent directional signals simply proxies for momentum, volatility, or hedging demand?

## 4. What would count as evidence?

A proposed measure should be evaluated using a pre-specified future-return horizon and a clear sign convention. Evidence should include:
- A measurable relationship with future underlying-equity returns.
- Stability across reasonable test periods and security groups.
- Incremental value relative to relevant baseline signals.
- Sensitivity to data coverage, liquidity, missing values, and outliers.
- Appropriate performance after considering turnover and implementation constraints where the platform permits.

A single attractive backtest is not sufficient.

## 5. What could falsify the hypotheses?

The initial hypotheses should be weakened or rejected if:
- The required fields are unavailable or cannot be aligned consistently.
- The relationship disappears after controlling for recent equity returns or volatility.
- Results depend on a narrow period, a few securities, or arbitrary parameter choices.
- Alternative definitions produce inconsistent signs.
- Apparent predictability is explained by data artifacts, stale observations, or survivorship/coverage effects.

## 6. Research boundaries

The initial project focuses on U.S. equities and listed options. It does not assume that every option-market variable is directional. Implied volatility is a model-implied quantity inferred from option prices; it is not a direct observation of the market's forecast of the stock's next return.

The specific Option6 fields, their definitions, coverage, update frequency, and permissible transformations must be checked before indicator formulas are finalized.

## 7. Current conclusion

No empirical conclusion has been reached. This document records the initial research question and the two branches to be investigated in parallel.
