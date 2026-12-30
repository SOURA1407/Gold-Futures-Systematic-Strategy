# Gold Futures result tables

These CSV files are exported from the saved outputs of the executed research notebook. They represent the recorded Yahoo Finance data run ending 11 December 2026. A fresh notebook run can produce different values if Yahoo Finance revises or extends its history.

## Core performance and walk-forward audit

| File | Contents |
|---|---|
| `oos_performance_comparison.csv` | OOS strategy and benchmark performance |
| `annual_performance.csv` | Calendar-year returns for strategy and controls |
| `walkforward_parameter_selections.csv` | Selected MA/volatility settings and training/test boundaries |
| `bootstrap_sharpe_comparison.csv` | Paired stationary-block bootstrap Sharpe differences and intervals |
| `leave_one_year_out_sharpe.csv` | Sharpe concentration diagnostic excluding each OOS year |
| `regime_performance.csv` | Strategy and Buy & Hold results by market regime |

## Data and signal diagnostics

| File | Contents |
|---|---|
| `data_quality_summary.csv` | Source, sample coverage and structural validation summary |
| `gold_return_characteristics.csv` | Descriptive close-to-close return statistics |
| `largest_overnight_gaps.csv` | Largest flagged overnight gaps |
| `training_ma_surface.csv` | Training-only moving-average parameter surface |
| `gap_event_summary.csv` | Summary of flagged sessions and their strategy-return contribution |
| `flagged_gap_sessions.csv` | Individual possible gap/roll/data-event observations |

## Robustness and execution sensitivity

| File | Contents |
|---|---|
| `transaction_cost_sensitivity.csv` | Full walk-forward reruns across modeled cost assumptions |
| `rebalance_band_sensitivity.csv` | Rebalance-band sensitivity |
| `volatility_lookback_sensitivity.csv` | Realised-volatility lookback sensitivity |
| `volatility_target_grid_sensitivity.csv` | Volatility-target candidate-grid sensitivity |
| `training_window_sensitivity.csv` | Expanding, three-year and two-year training windows |
| `ma_candidate_grid_sensitivity.csv` | Alternative moving-average candidate grids |
| `next_close_execution_sensitivity.csv` | Next-session close execution sensitivity |

**Interpretation:** the CSVs are research diagnostics, not proof of a live trading edge or contract-level futures P&L. The continuous-contract and execution-cost limitations described in the root README remain applicable.
