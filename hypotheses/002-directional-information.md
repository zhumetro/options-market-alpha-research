# Hypothesis R001-B — Directional Information in Options Markets

- **Status:** Proposed; not yet tested
- **Created:** 2026-12-23
- **Related research:** [R001](../research/001-research-question.md)

## 1. Hypothesis

Relative option-market pricing and, where available, option-trading activity may contain asymmetric information associated with the direction of subsequent underlying-equity returns.

The central question is whether upside-related and downside-related option information can be separated in a way that provides useful directional forecasts for the underlying stock.

This is not the claim that put activity is automatically bearish or call activity automatically bullish. Calls and puts can be used for hedging, spreads, volatility trades, and other non-directional strategies.

## 2. The key research setup: options abnormal, equity market still ordinary

A central idea for this project is to test whether options-market variables become unusual before conventional equity-market variables do.

The proposed event-like setup:

1. An option-market variable (for example, slope/skew or a call/put IV differential) moves to an unusually high or low level relative to its own history.
2. At the same observation time, the underlying stock's recent return, volume, and realized volatility are not yet unusually high or low.
3. Test whether the stock subsequently makes a directional move over 1, 3, 5, or 20 trading days.

This setup asks whether options data provide an early or incremental signal rather than merely confirming a move already visible in the stock.

“Unusual” and “ordinary” must be defined ex ante using historical distributions or fixed thresholds. They must not be tuned after inspecting forward returns.

## 3. Candidate information channels

### A. Relative option pricing

- Put-side versus call-side implied volatility, if separate fields are available.
- Changes in relative call and put IV.
- Changes in pre-aggregated surface slope/skew.
- Changes in implied-volatility surface asymmetry.

Earlier research notes proposed comparing changes in call IV and put IV separately. These should only be implemented if the relevant Option6 fields actually exist and are comparable in maturity and moneyness.

### B. Option activity, if supported by the dataset

- Relative call and put volume.
- Relative open interest or changes in open interest.
- Option activity relative to underlying equity activity.

The current Option6 documentation reviewed so far describes an implied-volatility dataset. It does not establish that call/put volume or open-interest fields are present. Do not assume these are available in Option6; treat them as a separate data-availability question.

### C. Distribution-based information

- Changes in option-implied asymmetry or tail pricing.
- Relative pricing of downside and upside tails.
- Curvature and slope measures as distinct dimensions.

## 4. Competing interpretations

An observed directional relationship could arise from:
- Directional speculation or informed trading.
- Hedging demand and insurance costs.
- Volatility risk premia.
- Liquidity imbalances or market-maker inventory.
- Recent underlying-stock price movement.
- Mechanical construction or data timing.

The research must avoid interpreting a proxy as direct evidence of trader intent.

## 5. Initial test matrix

For every eligible signal, examine forward underlying-equity returns over:
- 1 trading day
- 3 trading days
- 5 trading days
- 20 trading days

Compare:
- The full eligible universe.
- The subset with an abnormal option signal.
- The subset with an abnormal option signal while equity return, volume, and realized volatility remain ordinary.

The test should distinguish a signal's directional forecasting ability from its ability to forecast absolute movement or volatility. A curvature measure may be more relevant to magnitude than direction.

## 6. Controls and incremental information

Compare the option-based signal with:
- Recent equity returns and momentum.
- Short-term reversal.
- Realized volatility.
- Equity volume / liquidity, where available.
- Market and sector conditions.

The core test is whether options information adds predictive value beyond information already visible in the underlying equity market.

## 7. Data and timing requirements

- Confirm whether call and put fields are separately available.
- Confirm comparable maturity and moneyness, if the fields are contract-level or bucket-level.
- Confirm whether the field describes a trade, quote, volume, open interest, model output, or derived value.
- Confirm synchronization with the underlying equity data.
- Ensure that all predictors are known at the signal timestamp.
- Avoid future realized outcomes or forecast-evaluation fields whose values may only become available later.

## 8. Falsification

The hypothesis should be rejected or narrowed if:
- The signal has no stable relation to future returns.
- It is explained by conventional equity signals.
- It only predicts absolute movement or volatility, not return direction.
- It depends on a narrow period, a few securities, or arbitrary thresholds.
- The data fields are ambiguous, poorly covered, or not available at the time assumed.

## 9. Current status

**Untested.** Begin with the Option6 fields that are confirmed to exist. First test the available surface-shape measures; add call/put-specific or activity-based variables only if the dataset provides defensible inputs.
