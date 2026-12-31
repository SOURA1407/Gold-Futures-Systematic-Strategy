# Research notebook

The executed, self-contained research notebook is:

- [01_market_data_analysis_yahoo_gold_completed.ipynb](01_market_data_analysis_yahoo_gold_completed.ipynb)

The notebook includes its strategy, backtesting, validation, statistical and plotting functions. It downloads Yahoo Finance `GC=F` daily OHLCV data at runtime and writes archived tables and figures to `results/`.

The committed notebook preserves the outputs from the recorded run (Python 3.11.4). Its final automated validation cell reports that the checks passed. A fresh run can produce different results if Yahoo Finance revises or extends its historical data.
