# Nautilus Trader Readiness Verdict

Checked: 2026-05-27

## Simple Verdict

The platform is partially ready.

Ready:

- Python is installed: `3.13.7`.
- `uv` is installed: `0.10.0`.
- `nautilus_trader` is installed: `1.224.0`.
- `BacktestEngine` imports successfully.
- `BacktestNode` imports successfully.
- `pandas`, `numpy`, `pyarrow`, and the Alpaca Python package are installed.

Not ready:

- No local market-data files were found in this workspace.
- No Nautilus `ParquetDataCatalog` exists here yet.
- No trading strategy modules exist here yet.
- No backtest configs exist here yet.
- No walk-forward runner exists yet.
- No proof ledger exists yet.
- Broker/data credentials exist in the environment, but live trading must remain blocked until paper/sandbox mode, risk limits, and secret handling are explicitly verified.

## Practical Meaning

We can start building the historical testing harness now.

We cannot honestly claim proof of a money-making algorithm yet, because no historical backtests were run and no validated data catalog exists.

## Official Nautilus Constraints That Matter

- Nautilus supports Python `3.12-3.14` on its currently documented tested platforms.
- The high-level `BacktestNode` path is recommended for production-style config-driven backtesting with a `ParquetDataCatalog`.
- The low-level `BacktestEngine` path is useful for direct control and debugging.
- Nautilus supports market data from order book data down to bars, but data granularity must match the simulated book type.
- Bar data can be acceptable for slower strategies, while execution-sensitive strategies need quotes, trades, or order book data.
- Reports can export orders, fills, positions, PnL, and portfolio analysis for post-run validation.

Sources:

- https://nautilustrader.io/docs/latest/getting_started/installation/
- https://nautilustrader.io/docs/latest/concepts/backtesting/
- https://nautilustrader.io/docs/latest/getting_started/backtest_high_level/
- https://nautilustrader.io/docs/latest/getting_started/backtest_low_level/
- https://nautilustrader.io/docs/latest/concepts/data/
- https://nautilustrader.io/docs/latest/concepts/reports/

## Minimum Build Before First Real Test

1. Create a dedicated trading research scaffold.
2. Choose one first market/data source.
3. Ingest historical data into a Nautilus `ParquetDataCatalog`.
4. Write one simple baseline strategy and one no-trade smoke test.
5. Implement a standard report export: orders, fills, positions, equity curve, drawdown, monthly returns, and run metadata.
6. Add a JSONL or SQLite run ledger.
7. Enforce paper-only mode until a strategy passes historical, walk-forward, holdout, stress, and paper gates.

## Proof Standard

"Proof of success" means historical evidence good enough to justify the next test. It does not mean future profit is guaranteed.

Minimum proof before paper trading:

- Clean data acceptance report.
- In-sample sanity pass.
- Walk-forward pass.
- Final holdout pass.
- Fees, spread, slippage, and worse-fill stress pass.
- Parameter-neighborhood robustness pass.
- Reviewer signoff for no lookahead or impossible fill assumptions.

Minimum proof before limited live canary:

- Paper trading evidence for at least 30 trading days for low-frequency strategies, or 60-90 trading days for intraday strategies.
- Stable market data ingestion.
- Order and fill behavior matching modeled assumptions.
- No stale-data trades.
- No risk-limit breach.
- Manual kill switch tested.
