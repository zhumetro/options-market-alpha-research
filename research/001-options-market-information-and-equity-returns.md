# Research 001 — Can Options Market Information Predict Future Equity Returns?

- Researcher: zhumetro
- Initial record date: 2026-12-23
- Status: Research question defined; empirical validation pending
- Platform: WorldQuant BRAIN (Option6 dataset, subject to field availability)

## Research question

Can information embedded in the options market help predict future returns of the underlying U.S. equities, particularly before that information is fully reflected in the stock market?

The study asks whether the cross-section and dynamics of option-implied volatility and option-market activity contain incremental information about subsequent equity returns.

## Motivation

Option prices are influenced by the distribution of possible future underlying prices, time to expiration, interest rates, supply and demand, risk preferences, and market frictions. The implied-volatility surface therefore describes how the options market prices different regions of the underlying return distribution.

The empirical question is whether some features of this structure are systematically associated with subsequent equity returns. This motivation does not imply that option prices reveal informed trading or provide a direct forecast of realized returns.

## Initial research branches

### A. IV skew and curve structure

Investigate implied-volatility differences across option moneyness and maturity:

- Put-versus-call IV asymmetry;
- OTM put and OTM call IV relative to ATM IV;
- Skew level and changes in skew;
- Smile curvature, distinguished from skew;
- Differences across maturities (term structure).

Exact definitions depend on the available fields and documented conventions.

### B. Directional information

Investigate whether asymmetries in option pricing or activity are associated with the direction of subsequent underlying returns:

- Relative call/put activity, if reliable fields exist;
- Changes in IV across call/put moneyness;
- Downside-sensitive versus upside-sensitive option measures;
- Joint information from IV structure and option activity.

A directional interpretation must be tested, not inferred from the sign of a single variable.

## Empirical questions

1. Are candidate option measures associated with future equity returns?
2. Is the relationship cross-sectional, time-series, or both?
3. Does it persist across different forward-return horizons?
4. Does it add information beyond price-, volatility-, and volume-based baselines?
5. Is it robust across securities, market regimes, and reasonable parameter choices?
6. Can it be constructed without look-ahead bias or avoidable sample-selection distortions?

## Initial forward-return horizons

Candidate horizons: 1, 3, 5, and 20 trading days. These are initial investigation choices, not optimized parameters or fixed conclusions.

## Evidence standards

A profitable backtest alone is insufficient to establish a robust predictive relationship. Evaluation should consider field semantics, data coverage, signal timing, validation design, robustness, incremental value, turnover, costs, liquidity, and platform constraints.

## Current status and next step

No empirical conclusion has been established. First inspect Option6 field definitions and availability, then determine which candidate measures can be constructed consistently.
