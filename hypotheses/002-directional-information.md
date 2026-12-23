# Hypothesis R001-B — Directional Information in Options Markets

- **Status:** Proposed; not yet tested
- **Created:** 2026-12-23
- **Related research:** [R001](../research/001-research-question.md)

## 1. Hypothesis

Relative option-market pricing and, if available, option-trading activity may contain asymmetric information related to the direction of subsequent underlying-equity returns.

The central question is whether upside-related and downside-related option information can be separated in a way that provides useful directional forecasts for the underlying stock.

This is not the claim that put activity is automatically bearish or call activity automatically bullish. Calls and puts can be used for hedging, spreads, volatility trades, and other non-directional strategies.

## 2. Candidate information channels

### A. Relative option pricing
- Put-side versus call-side implied volatility.
- Changes in relative IV across comparable moneyness and maturities.
- Asymmetry and changes in the implied-volatility surface.

### B. Option activity, if the dataset supports it
- Relative call and put volume.
- Relative open interest or changes in open interest.
- Trading activity normalized by liquidity or contract characteristics, where appropriate.

### C. Distribution-based information
- Changes in option-implied asymmetry or tail pricing.
- Relative pricing of downside and upside tails.

These are candidate channels only. Availability and field definitions must be confirmed first.

## 3. Competing interpretations

An observed directional relationship could arise from:
- Directional speculation or informed trading.
- Hedging demand and insurance costs.
- Volatility risk premia.
- Liquidity imbalances or market-maker inventory.
- Recent underlying-stock price movement.
- Mechanical construction or data timing.

The research must avoid interpreting a proxy as direct evidence of trader intent.

## 4. Questions to test

- Do relative put/call pricing measures forecast future stock returns?
- Do activity measures add information beyond option prices and IV?
- Are signals more useful for identifying downside risk, upside opportunity, or both?
- Does the signal remain after controlling for recent stock returns and volatility?
- Is information concentrated in particular maturities, moneyness regions, or market regimes?

## 5. Validation requirements

The experiment record must state:
- Whether the field describes trades, quotes, volume, open interest, or a derived value.
- Whether call and put observations are comparable in maturity and moneyness.
- Whether observations are synchronized with the underlying stock data.
- The sign convention and normalization.
- Forecast horizon and evaluation method.
- Relevant controls and robustness checks.

## 6. Falsification and limitations

The hypothesis should be rejected or narrowed if the signal has no stable relation to future returns, is explained by conventional equity signals, or relies on ambiguous or poorly covered fields.

Put/call measures must not be labelled bullish or bearish without empirical validation and a clear interpretation of the underlying data.

## 7. Current status

**Untested.** First confirm which Option6 fields can support pricing-based and activity-based measures. Do not write Alpha expressions until that mapping is complete.
