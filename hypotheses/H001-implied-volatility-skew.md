# H001 — Implied-Volatility Skew and Future Equity Returns

- Created: 2026-12-23
- Status: Proposed; not tested
- Research branch: IV skew / volatility-surface structure

## Hypothesis

Cross-sectional differences or changes in the implied-volatility skew of a stock's listed options may contain information about that stock's subsequent returns.

A more specific possibility is that relative pricing of downside-sensitive and upside-sensitive options may be associated with subsequent negative or positive equity returns. The expected sign is intentionally left open until the measure, market convention, and mechanism are defined.

## Economic intuition to investigate

Implied volatility varies across strikes and maturities. This shape may reflect the market price of exposure to different parts of the underlying return distribution, as well as demand, supply, hedging pressure, risk premia, and market frictions.

Observed skew must not automatically be interpreted as a pure forecast of the physical probability of a decline or rise.

## Candidate measurements

Subject to field availability and field definitions:

1. OTM put IV relative to ATM IV;
2. OTM call IV relative to ATM IV;
3. Put-side versus call-side IV at comparable moneyness;
4. Changes in skew over time;
5. Skew measures at different maturities;
6. Smile curvature, treated separately from skew.

No formula is fixed yet. Definitions must specify moneyness, maturity matching, quote/price conventions, and treatment of missing or stale observations.

## Testable predictions

- Skew measures may have a cross-sectional relationship with forward equity returns.
- Changes in skew may contain information beyond the level of skew.
- Different maturities or moneyness regions may carry different information.
- Relationships may vary by market regime and security characteristics.

## Alternative explanations and confounders

Market-wide volatility repricing, earnings events, option liquidity and bid-ask effects, maturity/moneyness mismatch, crash-protection demand, volatility risk premia, overlapping return windows, and multiple testing.

## Falsification conditions

The hypothesis receives little or no support if the relationship disappears against sensible baseline controls, depends on an arbitrary narrow parameter choice, fails in validation, is driven by stale/sparse observations, or cannot be constructed consistently from the dataset.

## Next step

Inspect Option6 fields, units, coverage, timing, and definitions before selecting a skew formula.
