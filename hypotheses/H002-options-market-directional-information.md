# H002 — Directional Information in Options-Market Data

- Created: 2026-12-23
- Status: Proposed; not tested
- Research branch: Directional information

## Hypothesis

Asymmetries in option-implied volatility and, where suitable data exist, option-market activity may contain information about the direction of subsequent returns in the underlying equity.

This is a hypothesis about predictive information. It is not a claim that option traders necessarily possess private information or that call/put activity directly reveals bullish or bearish positioning.

## Mechanisms to distinguish

1. **Directional expectations:** option prices may differ because participants have different expectations about future price moves.
2. **Hedging demand:** options may be bought to hedge existing exposures rather than express a directional view.
3. **Risk premia:** options may be expensive because investors pay for insurance or convexity.
4. **Liquidity and market structure:** spreads, quote quality, and trading frictions may create apparent asymmetries.

These mechanisms should not be treated as equivalent.

## Candidate information

Subject to actual BRAIN field availability:

- Relative call/put IV at comparable moneyness and maturity;
- Changes in upside- versus downside-sensitive IV;
- Call/put volume or trade-activity measures, if available and well-defined;
- Activity normalized against an appropriate baseline;
- Joint measures combining IV structure and option activity.

## Testable predictions

- Directional option measures may be associated with forward equity returns.
- Changes may be more informative than levels.
- Combining pricing and activity information may add value beyond either alone.
- Relationships may be asymmetric for positive and negative future returns.

The sign and functional form remain open pending field definitions and theoretical refinement.

## Controls and robustness

Underlying returns and momentum, realized and market volatility, trading volume and liquidity, earnings/event windows where identifiable, consistent maturity and moneyness, sector/regime effects, validation, and multiple-testing discipline.

## Falsification conditions

The hypothesis is not supported if the apparent relationship is unstable, disappears against simple baselines, is driven by poor-quality observations, or fails in validation.

## Next step

Establish which option pricing and activity fields are actually available, then define and test one measurable directional variable at a time.
