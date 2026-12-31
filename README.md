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

The recorded notebook run covers 4 January 2023–11 December 2026 (992 daily observations).

| Metric | Walk-forward strategy | Buy & Hold |
|---|---:|---:|
| Cumulative return | 85.19% | 102.15% |
| CAGR | 16.95% | 19.58% |
| Sharpe ratio | 1.392 | 0.961 |
| Maximum drawdown | -14.72% | -34.28% |
| Annualised volatility | 11.74% | 20.90% |
| Average exposure | 56.56% | 100.00% |

The strategy reduced realised volatility and drawdown in this sample, but did **not** beat Buy & Hold in absolute return. Paired stationary-block bootstrap intervals for Sharpe differences include zero; the apparent risk-adjusted advantage is therefore not statistically established.

### Walk-forward parameter selections

The annual selection procedure selected the **20/100-day moving-average pair with a 12% annualised volatility target in each of the four test folds (2023–2026)**. Each selection used an expanding training window ending before the relevant test period. The selected settings and exact training/execution/test boundaries are archived in [the parameter-selection table](results/tables/walkforward_parameter_selections.csv).

## Results and figures

The `results/` directory contains exports from the executed notebook, not newly invented or manually reconstructed strategy outcomes.

### Key tables

- [Out-of-sample performance comparison](results/tables/oos_performance_comparison.csv)
- [Annual performance](results/tables/annual_performance.csv)
- [Walk-forward parameter selections](results/tables/walkforward_parameter_selections.csv)
- [Paired bootstrap Sharpe comparison](results/tables/bootstrap_sharpe_comparison.csv)
- [Market-regime performance](results/tables/regime_performance.csv)
- [Transaction-cost sensitivity](results/tables/transaction_cost_sensitivity.csv)
- [Execution-price sensitivity](results/tables/next_close_execution_sensitivity.csv)

The remaining CSV exports cover data-quality checks, the training-only MA surface, leave-one-year-out concentration, rebalance bands, volatility lookbacks and targets, training-window and MA-grid sensitivity, and flagged gap sessions. See [results/tables/README.md](results/tables/README.md) for the full index.

### Key figures

- [Gold market-data overview](results/figures/01_actual_gold_data_overview.svg)
- [Training-only MA parameter surface](results/figures/02_training_ma_heatmap.svg)
- [Out-of-sample equity and drawdown](results/figures/03_oos_equity_drawdown.svg)
- [Walk-forward exposure](results/figures/04_walkforward_exposure.svg)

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

1. Create and activate a Python 3.11.4 environment. The recorded notebook run reported pandas 3.0.5, NumPy 2.4.6 and Matplotlib 3.11.2.
2. Install dependencies:

   ```bash
   python -m pip install -r requirements_quant_gold.txt
   ```

3. Open [the research notebook](notebooks/01_market_data_analysis_yahoo_gold_completed.ipynb) in Jupyter or VS Code and run the cells from top to bottom.
4. The notebook downloads daily OHLCV data from Yahoo Finance using `yfinance`. It now writes tables to `results/tables/` and figures to `results/figures/`. Data availability and returned history can change over time; a fresh run may not reproduce the archived figures exactly.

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

The accompanying PDF report is available at [reports/Gold_Futures_Trend_Following_Research_Report_Revised.pdf](reports/Gold_Futures_Trend_Following_Research_Report_Revised.pdf).
