# Option6 Initial Field Map

- **Source reviewed:** WorldQuant BRAIN documentation, “Option6 Implied volatility (IV)”
- **Documentation captured by the author:** 2026-12-13
- **Reviewed for this project:** 2026-12-23
- **Status:** Initial map; verify every field in the live Data Explorer before use.

Official documentation page:
https://platform.worldquantbrain.com/learn/documentation/understanding-data/getting-started-option6-implied-volatility-iv

## 1. Dataset-level characteristics

The saved documentation states:
- Category: Option → Option Volatility.
- Data type: MATRIX only.
- Delay 0: 131 fields; Delay 1: 133 fields.
- Listed universes include TOP3000, TOP500, TOP200, TOP1000, TOPSP500, and TOP2000.
- Documented coverage: 97% on USA/D0 and 95% on USA/D1.

These are values from the captured documentation and may change. Confirm the current dataset configuration in BRAIN.

## 2. Candidate fields by family

### A. Constant-maturity implied volatility

| Field | Captured documentation description | Initial interpretation |
|---|---|---|
| `opt6_30div` | Short-dated constant-maturity ATM IV; despite the “30” in the name, the described underlying window is 20 days | Short-dated ATM IV anchor |
| `opt6_vimta3m` | ATM IV for options expiring in the third calendar month | Longer-tenor ATM IV |
| `opt6_ivpctile1m` | One-month range percentile | Relative position of IV within its recent range |

The documentation says these interpolated series move slowly by construction and behave more like macro-style data than noisy contract-level observations.

### B. Volatility surface shape

| Field | Captured documentation description | Initial research role |
|---|---|---|
| `opt6_slopeinf` | Implied infinite slope | Main candidate skew/slope measure |
| `opt6_slopeavg1m` | One-month rolling average of slope | Shorter baseline |
| `opt6_slopeavg1y` | One-year rolling average of slope | Longer baseline |
| `opt6_slopestd1y` | One-year dispersion of slope | Historical variability |
| `opt6_slopepctile` | One-year percentile rank of slope | Relative extremeness |
| `opt6_derivinf` | Implied derivative extrapolated to infinite strike | Candidate curvature / tail-shape measure |
| `opt6_vired` | Describes how quickly the smile tilts away from ATM toward OTM calls | Additional smile-shape measure |

The captured documentation characterizes slope as related to relative downside-put versus upside-call demand, and derivative as related to tail risk versus the body. The exact units, sign convention, and construction need to be verified in the live field descriptions.

**Important:** these are pre-aggregated surface-shape measures. The documentation captured here does not establish that individual OTM put IV, ATM put/call IV, or OTM call IV fields are available. Do not assume a manual put-minus-ATM skew formula can be reconstructed from this list.

### C. Forecast family

| Field | Captured documentation description | Initial research role |
|---|---|---|
| `opt6_2rtscf` | R-squared associated with the 20-day realized-volatility forecast | Possible model-fit / confidence variable |
| `opt6_fcstr2imp` | R-squared associated with the 20-day implied-volatility forecast | Possible model-fit / confidence variable |

**Look-ahead warning:** the documentation describes these fields in terms of how well a forecast predicted a value 20 days later. Before using either as a contemporaneous filter, establish exactly when the field becomes available and whether its value at date *t* contains information from date *t*+20. Do not use it in a predictive Alpha unless the timestamp semantics rule out look-ahead.

### D. Earnings-effect series

- `opt6_impliediee`: market-implied earnings effect.
- `opt6_absavgernmv`: average absolute stock-price move associated with the next earnings announcement.
- `opt6_lastern`: date of the last earnings release.
- The captured documentation flags `opt6_nexterntod` and `opt6_lasterntod` as deprecated; avoid them unless current documentation says otherwise.

Potential use: identify or control for earnings-related effects. Do not mix event-driven and non-event-driven interpretations without a clear design.

### E. Dividend inputs

- `opt6_divyield`: annualized dividend yield.
- `opt6_divfreq`: dividend frequency.
- `opt6_divamt`: dividend amount.

These are inputs to the options pricing engine, not direct directional option-trading measures.

### F. Cross-asset ratios

Captured examples:
- `opt6_ivspyratio`
- `opt6_ivspyratioavg1y`
- `opt6_ivetfratio`
- `opt6_ivetfratioavg1m`
- `opt6_correlspy1m`
- `opt6_correletf1y`

These may help distinguish stock-specific option conditions from broad market or sector volatility conditions. Verify each exact field and its corresponding metric before use.

## 3. Initial research priority

1. Verify the slope and shape fields in Data Explorer.
2. Start with `opt6_slopeinf` and `opt6_slopepctile` as separate candidate signals.
3. Examine changes and deviations from the documented rolling baselines.
4. Treat `opt6_derivinf` and `opt6_vired` as separate curvature/smile-shape candidates.
5. Use ATM IV fields as controls or context, not automatically as directional signals.
6. Defer forecast-fit fields until their availability timing is confirmed.
7. Do not assume volume/open-interest fields exist in Option6.

## 4. Platform usage notes from captured documentation

The documentation advises:
- Backfill sparingly; a short five-day backfill may be enough for occasional missing observations, while dense interpolated IV and forecast-fit fields may not need backfill.
- Raw volatility-surface fields may be better suited to Sector neutralization; pre-adjusted SPY/ETF ratio fields may pair more cleanly with Market neutralization.
- Constant-maturity IV and rolling ratio averages are already smoothed. Avoid redundant smoothing.
- For smoothed series, consider changes, average differences, or time-series standardization over longer windows rather than very short windows.
- Be cautious with correlations between mechanically related Option6 fields; consider residualization or standardized spreads where justified.

These are starting recommendations from the platform documentation, not guaranteed optimal settings for this research.

## 5. Open verification checklist

- [ ] Confirm current Option6 dataset and delay.
- [ ] Confirm each candidate field exists in the selected universe.
- [ ] Read exact field description, units, and sign convention.
- [ ] Check coverage and missing-value behaviour.
- [ ] Check update frequency and timestamp alignment.
- [ ] Confirm no field embeds future realized outcomes.
- [ ] Record field-level decisions before Alpha construction.
