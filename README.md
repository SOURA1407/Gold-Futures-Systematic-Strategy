# Gold Futures Systematic Strategy Research

A reproducible quantitative research study of a long-only gold trend-following strategy combining moving-average signals with volatility-targeted exposure.

## Research question

Does a moving-average trend filter combined with volatility-targeted position sizing improve the risk profile of passive gold exposure after modeled transaction costs, when parameters are selected using an annual walk-forward process?

## Strategy overview

- **Instrument:** Yahoo Finance COMEX Gold Futures continuous series (`GC=F`).
- **Signal:** long-only moving-average trend filter.
- **Position sizing:** inverse trailing realised-volatility targeting, capped at 1.0x exposure.
- **Execution convention:** signal at close, baseline execution at the next session's open.
- **Transaction costs:** modeled at 5 basis points per unit of exposure turnover in the baseline.
- **Validation:** annual walk-forward parameter selection, benchmark comparisons, robustness checks and execution-price sensitivity.

## Headline out-of-sample results

The uploaded research report records the following results for 4 January 2023–11 December 2026:

| Metric | Walk-forward strategy | Buy & Hold |
|---|---:|---:|
| Cumulative return | 85.19% | 102.15% |
| CAGR | 16.95% | 19.58% |
| Sharpe ratio | 1.392 | 0.961 |
| Maximum drawdown | -14.72% | -34.28% |
| Annualised volatility | 11.74% | 20.90% |

The strategy reduced realised volatility and drawdown in this sample, but did **not** beat Buy & Hold in absolute return. Paired bootstrap intervals for Sharpe differences include zero; the apparent risk-adjusted advantage is therefore not statistically established.

## Repository layout

```text
.
├── README.md
├── requirements_quant_gold.txt
├── .gitignore
├── notebooks/
├── reports/
├── results/
│   ├── figures/
│   └── tables/
├── data/
└── documentation/
```

## Reproduction

1. Create and activate a Python environment (Python 3.11 was used for the recorded run).
2. Install dependencies:

   ```bash
   python -m pip install -r requirements_quant_gold.txt
   ```

3. Open the notebook in Jupyter or VS Code and run the cells from top to bottom.
4. The notebook downloads daily OHLCV data from Yahoo Finance using `yfinance`. Data availability and returned history can change over time; the report's recorded results correspond to the data retrieval timestamp documented in the report.

## Important limitations

- `GC=F` is a continuous front-month series, not a dated-contract history. The analysis does not reconstruct actual contract rolls, roll fills or calendar-spread costs.
- The modeled basis-point cost is not an observed execution cost. Commissions, bid–ask spread, market impact, taxes and broker fees are not separately measured.
- Contract multipliers, whole-contract rounding, initial/maintenance margin, variation margin and funding/collateral mechanics are not modeled.
- A large price move flagged in the sample (including the 30 January 2026 observation) requires independent verification against dated futures or another reliable gold-price series.
- The walk-forward out-of-sample period is limited to 2023–11 December 2026. Parameter and design choices still create researcher degrees of freedom.
- Bootstrap results do not establish a statistically significant Sharpe advantage.

**Research status:** completed historical research prototype; not production-ready and not a claim of live or contract-level verified futures P&L. For research and educational purposes only; not investment advice.

## Data source

- [Yahoo Finance – GC=F historical data](https://finance.yahoo.com/quote/GC%3DF/history/)
- [yfinance download documentation](https://ranaroussi.github.io/yfinance/reference/api/yfinance.download.html)


## Research report

The accompanying PDF report is available at [`reports/Gold_Futures_Trend_Following_Research_Report_Revised.pdf`](reports/Gold_Futures_Trend_Following_Research_Report_Revised.pdf).
