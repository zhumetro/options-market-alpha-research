# Research Log — 2026-12-23: Option6 Field Review

## Source reviewed

The author's saved copy of the WorldQuant BRAIN documentation page “Option6 Implied volatility (IV),” captured on 2026-12-13.

Official documentation:
https://platform.worldquantbrain.com/learn/documentation/understanding-data/getting-started-option6-implied-volatility-iv

## What the documentation establishes

Option6 is an implied-volatility dataset with pre-aggregated information about:
- Constant-maturity ATM implied volatility.
- Volatility-surface slope and shape.
- Forecasts and forecast-fit measures.
- Earnings effects.
- Dividend inputs.
- Ratios relative to SPY and sector ETFs.

The surface-shape candidate fields documented include:
- `opt6_slopeinf`
- `opt6_slopeavg1m`
- `opt6_slopeavg1y`
- `opt6_slopestd1y`
- `opt6_slopepctile`
- `opt6_derivinf`
- `opt6_vired`

## Important refinement to the research plan

The initial idea of manually calculating OTM put IV minus ATM IV is not yet shown to be directly implementable from the captured Option6 field list. The documentation describes pre-aggregated slope and curvature fields. We must verify whether individual strike/delta-specific IV fields are available before committing to a manual skew formula.

The first practical tests should therefore begin with the documented slope fields, while preserving the broader research question about curve shape.

## Look-ahead concern identified

The documentation describes certain forecast-fit fields as measuring how well a 20-day forecast performed. Their exact timestamp semantics must be verified before they are used as Alpha inputs or filters. A value that depends on a future realized outcome cannot be used as if it were known at the forecast origin.

## Research design preserved

The main experiment remains:
- Identify unusual options-surface observations.
- Restrict to observations where recent stock returns, volume, and realized volatility are still ordinary under pre-defined rules.
- Test subsequent stock returns over 1, 3, 5, and 20 trading days.
- Compare with equity-only baselines.
- Separate directional prediction from absolute-return / volatility prediction.

## Decisions

- Start with `opt6_slopeinf` and `opt6_slopepctile` as separate candidates, after confirming them in Data Explorer.
- Investigate slope changes and deviations from rolling baselines.
- Treat `opt6_derivinf` and `opt6_vired` as separate shape candidates.
- Do not assume Option6 contains call/put volume or open-interest data.
- Do not finalize a bullish/bearish sign until the field's sign convention is verified.

## Next action

Inspect the live Option6 fields in WorldQuant BRAIN Data Explorer, record the exact descriptions and availability, then create the first simple Alpha tests. No backtest result is claimed in this entry.
