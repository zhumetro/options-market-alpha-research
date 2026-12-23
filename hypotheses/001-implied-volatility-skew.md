# Hypothesis R001-A — Implied-Volatility Skew and Future Equity Returns

- **Status:** Proposed; not yet tested
- **Created:** 2026-12-23
- **Related research:** [R001](../research/001-research-question.md)

## 1. Hypothesis

The relative pricing of options across strikes, represented by the shape of the implied-volatility smile or skew, may contain information about the distribution of future underlying-equity returns.

In particular, asymmetry between downside-oriented and upside-oriented options may be associated with subsequent stock-return direction or magnitude.

This is deliberately stated as a broad hypothesis. The expected sign, exact construction, and forecast horizon remain open until the data definitions and relevant literature have been reviewed.

## 2. Possible mechanisms to investigate

These mechanisms are competing explanations, not facts established by this project:

1. **Demand and supply pressure:** Differences in demand for downside and upside protection may affect relative option prices.
2. **Risk-neutral distribution information:** Option prices across strikes may encode information about the risk-neutral distribution, subject to assumptions and market frictions.
3. **Risk compensation:** Skew may reflect compensation for bearing risks rather than a forecast of the physical probability of future price moves.
4. **Hedging and institutional positioning:** Option demand may reflect portfolio hedging or structured-product activity, not necessarily directional information.
5. **Market conditions:** The relationship may vary with volatility regimes, liquidity, and market stress.

A key research task is to distinguish predictive information from risk premia and hedging effects.

## 3. Candidate measurements — not yet finalized

Potential families of measures:
- Put-versus-call IV differences at comparable absolute or standardized moneyness.
- OTM put IV relative to ATM IV.
- OTM call IV relative to ATM IV.
- Put-side and call-side slope measures.
- Changes in skew over time.
- Curvature of the IV smile.
- Differences in skew across maturities.

No formula should be selected until Option6 field semantics, units, strike conventions, maturity conventions, and data coverage are verified.

## 4. Empirical questions

- Does the skew level predict future returns?
- Does the change in skew predict future returns more effectively than its level?
- Is the relationship directionally consistent across forecast horizons?
- Is the relationship nonlinear or concentrated in particular volatility regimes?
- Does skew add information beyond recent returns, realized volatility, and other baseline variables?

## 5. Validation design to be specified

Before testing, record:
- Exact Option6 source fields and definitions.
- Moneyness and maturity matching rules.
- Sign convention for the skew measure.
- Observation frequency and handling of missing/stale values.
- Forward-return horizons.
- Baseline controls and comparison signals.
- Outlier treatment and universe coverage.

## 6. Falsification and limitations

The hypothesis is not supported if the relationship is absent, unstable, or fully explained by baseline variables. A negative result is informative and should be retained.

Even if skew predicts returns, that alone does not establish that options traders possess superior information. Risk compensation, hedging demand, liquidity, and mechanical relationships are alternative explanations.

## 7. Current status

**Untested.** The next step is to map the available Option6 fields to the candidate measurements without assuming that all required inputs exist.
