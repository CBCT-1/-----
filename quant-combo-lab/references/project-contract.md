# Project Contract

`scripts/run_quant_combo_lab.py` is only an orchestrator. The backtests themselves live in the user's
strategy project (the folder passed as `--project` or `QUANT_LAB_PROJECT`), not in this skill.
Any project can work with this skill if it follows the contract below.

## Dependencies

- Python 3.9+ with the packages in `../requirements.txt`.
- The runner uses the same Python interpreter it was started with to call the project scripts,
  so install the project's own dependencies into that environment too.

## Project Scripts

All scripts sit at the project root and are run with the project root as the working directory.
A missing script is skipped (the runner prints `MISSING`); if every requested script is missing
the runner stops unless `--skip-run` is used.

| Script | Run when | Arguments passed | Must write |
|---|---|---|---|
| `run_strategy_lab_2025.py` | default (skip with `--skip-lab`) | `--start YYYY-MM-DD --end YYYY-MM-DD --max-specs N` | `results/strategy_lab_2025/strategy_lab_summary.csv` |
| `run_massive_full_market_search.py` | default (skip with `--skip-massive`) | `--start YYYY-MM-DD --end YYYY-MM-DD --max-specs N --seed N` | `results/massive_full_market_search/massive_full_market_summary.csv` |
| `run_active_models_2y_backtest.py` | only with `--include-active` | `--end YYYY-MM-DD` | `results/active_daily_models/active_models_2y_backtest_summary_mainboard.csv` and `results/active_daily_models/active_models_2y_backtest_summary_script_original.csv` |

A script must exit with code 0 on success; a non-zero exit stops the whole run.

## Summary CSV Columns

One row per strategy spec. Column names the runner reads:

| Column | Meaning | Required |
|---|---|---|
| `strategy` | unique strategy name (if absent, the first column is used) | yes |
| `annual_return` | annualized return as a fraction (0.25 = 25%) | yes |
| `max_drawdown` | maximum drawdown as a negative fraction (-0.12 = -12%) | yes |
| `calmar` | annual return / abs(max drawdown) | recommended |
| `sharpe` | annualized Sharpe ratio | recommended |
| `final_equity` | ending account value | recommended |
| `trade_count` | number of trades | recommended |
| `total_cost` | commissions, taxes, fees and slippage | optional |

Missing optional columns are filled with NA and treated as neutral (or worst-case for drawdown)
in the ranking objective.

## Data Layout (A-share projects)

See `a-share-local-project.md`. Typical layout:

- `data/a_share/history/*.parquet`: daily OHLCV per code
- `data/a_share/tradable_universe_<date>.csv`
- `results/`: all script outputs

## Output

The runner writes `combined_strategy_summary.csv` and `combined_strategy_report.md` to
`<project>/results/quant_combo_lab/`, or to `--out-dir` if given.
