# Methodology

## Market data

Daily OHLCV observations are retrieved from Yahoo Finance for `GC=F`. The notebook performs structural OHLC checks and flags unusually large close-to-close moves, overnight gaps and calendar gaps without silently deleting observations.

## Signal and sizing

The strategy is long-only. A moving-average trend condition determines whether exposure is permitted. When the trend is active, exposure is scaled inversely with trailing realised volatility and capped at 1.0x; leverage and short positions are not permitted. A rebalance band is used to reduce small exposure changes.

## Timing and costs

The baseline computes the signal at the close and applies the target exposure at the next session's open. Returns use the open-to-open convention. A linear 5 bps cost per unit of exposure turnover is modeled; this is an assumption, not an observed fill-cost estimate.

## Walk-forward selection

Annual parameter selection begins in 2023. Each test year uses only information available before that year, with an expanding training window and a minimum training sample requirement. The notebook also evaluates benchmark controls and execution-price sensitivity.

## Interpretation

The reported strategy has lower realised volatility and drawdown than 1.0x Buy & Hold in the evaluated sample, but lower cumulative return and CAGR. Paired bootstrap intervals for Sharpe differences include zero. The result is therefore evidence of a potentially smoother historical return profile, not proof of a statistically significant trading edge.

## Limitations

Yahoo's continuous front-month series does not provide verified dated-contract rolls, roll fills or calendar-spread costs. The backtest also omits contract multipliers, whole-contract rounding, margin and variation-margin cash flows, funding, and separately observed commissions, spread, market impact and taxes. The unusually large 30 January 2026 close-to-close move should be checked against an independent source before economic interpretation.
