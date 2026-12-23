# Hypothesis R001-A — Implied-Volatility Skew and Future Equity Returns

- **Status:** Proposed; not yet tested
- **Created:** 2026-12-23
- **Related research:** [R001](../research/001-research-question.md)
- **Dataset note:** Initial candidate fields identified from the user's saved WorldQuant BRAIN Option6 documentation; field-level semantics still require confirmation in Data Explorer.

## 1. Hypothesis

The relative pricing of options across strikes, represented by the shape of the implied-volatility surface, may contain information about the distribution and direction of future underlying-equity returns.

In particular, asymmetry between downside-oriented and upside-oriented option pricing may be associated with subsequent stock-return direction or magnitude.

This is deliberately stated as a broad hypothesis. The expected sign, exact construction, and forecast horizon remain open until field definitions and relevant literature have been reviewed.

## 2. Candidate mechanisms

These are competing explanations, not facts established by this project:

1. **Demand and supply pressure:** Differences in demand for downside and upside protection may affect relative option prices.
2. **Risk-neutral distribution information:** Option prices across strikes may encode information about the risk-neutral distribution, subject to assumptions and market frictions.
3. **Risk compensation:** Skew may reflect compensation for bearing risks rather than a forecast of the physical probability of future price moves.
4. **Hedging and inventory:** Option demand may reflect portfolio hedging or market-maker inventory, not necessarily directional speculation.
5. **Market conditions:** The relationship may vary with volatility regimes, liquidity, and market stress.

A key task is to distinguish predictive information from risk premia and hedging effects.

## 3. Option6 candidate fields

The saved BRAIN Option6 documentation describes a pre-aggregated volatility-surface shape family:

| Field | Documentation description | Research use to investigate |
|---|---|---|
| `opt6_slopeinf` | Implied infinite slope | Candidate cross-strike skew/slope level |
| `opt6_slopeavg1m` | One-month rolling average of slope | Smoothed short-horizon baseline |
| `opt6_slopeavg1y` | One-year rolling average of slope | Longer-term baseline |
| `opt6_slopestd1y` | One-year dispersion of slope | Historical variability / normalization |
| `opt6_slopepctile` | One-year percentile of slope | Relative extremeness of current slope |
| `opt6_derivinf` | Implied derivative extrapolated to infinite strike | Candidate surface-curvature / tail-shape measure |
| `opt6_vired` | Describes how quickly the smile tilts away from ATM toward OTM calls | Candidate smile-shape measure; exact sign and units need confirmation |

The documentation describes the slope as capturing the relative demand for downside puts versus upside calls, and the derivative as capturing tail risk relative to the body. These are provider descriptions, not proof that the fields predict returns.

**Important limitation:** the documented Option6 fields appear to provide pre-aggregated surface-shape measures. They do not, by themselves, establish that raw OTM put IV, ATM IV, and OTM call IV are individually available. Therefore, do not assume that a manually calculated `OTM Put IV - ATM IV` or a symmetric curvature formula can be built from Option6 until the actual field list confirms it.

## 4. Candidate signal families

Test in stages rather than combining everything immediately:

- **Level:** current slope / skew measure, if its sign convention is confirmed.
- **Relative level:** `opt6_slopepctile` or a time-series standardized value.
- **Change:** change in slope over a suitable window.
- **Deviation from baseline:** current slope relative to `opt6_slopeavg1m` or `opt6_slopeavg1y`.
- **Curvature:** `opt6_derivinf` and `opt6_vired`, treated as separate candidate variables until their definitions are verified.

Because some fields are already rolling averages or percentiles, avoid blindly smoothing them again.

## 5. Primary empirical question

Does an unusually high or low options-surface skew measure precede future stock-return moves, especially when conventional equity-market variables have not yet become unusual?

This motivates a specific conditional test:

1. Identify observations where the option-surface measure is unusually high or low relative to its own history.
2. Separately identify observations where recent stock return, stock volume, and realized volatility remain within their ordinary historical ranges.
3. Test whether the option signal predicts subsequent stock returns in this subset.
4. Compare with the unconditional result and with baseline equity-only signals.

The definition of “ordinary” must be specified quantitatively before running the experiment; it must not be selected after seeing the results.

## 6. Forecast horizons

Initial horizons to investigate: **1, 3, 5, and 20 trading days**.

The horizons are exploratory. Record overlap, return construction, and any effects of serial correlation. Do not select the best horizon after repeated unrecorded trials.

## 7. Controls and alternative explanations

At minimum, investigate whether the relationship survives controls or comparisons involving:
- Recent underlying-stock returns / momentum and short-term reversal.
- Realized volatility.
- Equity trading volume or liquidity proxies, if available.
- Broad market or sector conditions.
- Earnings-related periods where appropriate.
- Sector-level differences in volatility pricing.

A signal that merely repackages recent stock movement or a general volatility shock does not establish the proposed incremental information.

## 8. Data and timing safeguards

- Confirm exact field definitions, units, update timing, and coverage in Data Explorer.
- Confirm that each field is observable at the Alpha evaluation timestamp.
- Do not use a field that incorporates future realized outcomes as though it were known contemporaneously.
- The Option6 documentation describes some forecast-fit fields by reference to how a 20-day forecast performed; their timestamp and availability must be checked before any use as a filter.
- Use only limited backfilling where justified by the field documentation; avoid carrying stale option-surface values forward for long periods.

## 9. Falsification and limitations

The hypothesis is not supported if the relationship is absent, unstable, or fully explained by baseline variables. A negative result is informative and should be retained.

Even if skew predicts returns, that alone does not establish that options traders possess superior information. Risk compensation, hedging demand, liquidity, and mechanical relationships are alternative explanations.

## 10. Current status and next step

**Untested.** First confirm the Option6 shape fields and their semantics in Data Explorer. Then build separate, interpretable tests for slope level, relative extremeness, change, and curvature. Do not combine them into a single Alpha before understanding their individual behaviour.
