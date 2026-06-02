# Nautilus Trader Agent Plans

Created: 2026-05-27

Goal: have three agents propose historically testable algorithm plans and a proof process using Nautilus Trader. This is research planning, not investment advice, and not a claim of guaranteed profit.

## Agent Roster

| Mission name | Tool nickname | Agent id | Output |
| --- | --- | --- | --- |
| Aurora | Curie | 019e6aaa-1ba5-7642-9278-71bbc762522b | Diversified futures time-series momentum |
| Borealis | Jason | 019e6aaa-2f7d-71f3-8fd5-00d35abf4306 | Intraday futures session range continuation |
| Caldera | Singer | 019e6aaa-435e-7692-88bb-e4efe7de0ea3 | Proof, governance, readiness gates |

## Aurora Plan: Diversified Futures Time-Series Momentum

Thesis: medium-term trends across liquid futures can persist because of slow hedging flows, behavioral underreaction, and macro regime persistence.

Universe:

- Equity index, rates, FX, energy, metals, and grains futures.
- Example symbols: `ES`, `NQ`, `RTY`, `YM`, `ZF`, `ZN`, `ZB`, `UB`, `6E`, `6J`, `6B`, `6A`, `6C`, `6S`, `CL`, `RB`, `HO`, `NG`, `GC`, `SI`, `HG`, `ZC`, `ZS`, `ZW`.

Core signal:

```text
momentum_i = ln(adjusted_close_i[t-21] / adjusted_close_i[t-252])
signal_i = +1 if momentum_i > 0
signal_i = -1 if momentum_i < 0
signal_i = 0 if data, roll, or liquidity checks fail
```

Sizing:

- EWMA volatility with 60-day half-life.
- Volatility floor 8%, cap 80%.
- Risk per market scales by active universe size.
- Monthly rebalance.
- Roll 5 business days before first notice or last trade date.
- Base costs: broker/exchange fees plus 1 tick slippage per side.
- Stress costs: 2x and 3x slippage.

Required data:

- Contract-level daily futures OHLCV/settlement data from at least 2004-01-01 through 2025-12-31.
- Point-in-time roll calendars, volume/open interest, tick size, multiplier, currency, session calendar, margins, commissions, and fees.

Pass thresholds:

- OOS Sharpe >= 0.70.
- OOS max drawdown <= 25%.
- OOS CAGR >= 6%.
- Calmar >= 0.35.
- 3x slippage stress Sharpe >= 0.45.
- No one instrument >25% of total OOS PnL.
- No one asset class >50% of total OOS PnL.
- Rolling 3-year OOS returns positive in at least 70% of windows.

Best use:

- Strong first institutional-style strategy candidate once futures data and roll metadata exist.
- Not the fastest to implement because clean futures metadata is demanding.

## Borealis Plan: Session Range Continuation

Thesis: when the first 30 minutes of the U.S. regular session defines a compact range, a breakout aligned with prior daily trend can continue as institutional flow expands through the session.

Universe:

- Start with micro CME equity index futures: `MES`, `MNQ`.
- Confirm on `ES`, `NQ`.

Core rules:

- Use 5-minute RTH bars, 09:30-16:00 America/New_York.
- Opening range: 09:30-10:00.
- Long only if prior daily close > prior 50-day EMA.
- Short only if prior daily close < prior 50-day EMA.
- Prior `ATR14 / close` must be below its rolling 252-session 90th percentile.
- Opening range width must be between `0.10 * ATR14_daily` and `0.75 * ATR14_daily`.
- At 10:00, place stop entries just beyond the opening range.
- Cancel unfilled entries at 14:30.
- Force flat at 15:55.
- Risk 0.25% per instrument and max 0.50% same-day new risk.
- Daily kill switch at -0.75% equity.

Required data:

- 5-minute OHLCV RTH bars for MES/MNQ, ideally 2016-01-01 through 2025-12-31.
- Daily bars for EMA/ATR.
- Instrument definitions, tick size, multiplier, session calendar, expiry/roll metadata, fees, and slippage assumptions.
- Prefer tick or quote data for stronger execution validation.

Pass thresholds:

- OOS profit factor >= 1.15.
- OOS annualized Sharpe >= 0.80.
- OOS max drawdown <= 12%.
- At least 250 OOS trades.
- At least 60% of rolling 12-month windows net positive.
- Doubled fees/slippage profit factor >= 1.05.
- At least 65% of nearby parameter variants profitable OOS.

Best use:

- Faster to test than Aurora if intraday futures bars are available.
- More sensitive to execution realism and bar-fill assumptions.

## Caldera Plan: Proof And Governance

Full artifact:

- `C:\Users\MP3-Backup\Documents\New project 3\CALDERA_NAUTILUS_PROOF_PLAN.md`

Core proof standard:

- Pre-register hypothesis, universe, parameters, data sources, benchmark, and pass/fail thresholds before tuning.
- Accept data only after QA for missing intervals, duplicates, timestamps, price precision, session boundaries, and raw-vs-catalog reconciliation.
- Run a no-trade strategy, benchmark strategy, and simple smoke-test strategy before candidate research.
- Use walk-forward validation and a final untouched holdout.
- Stress with 2x/3x costs, worse fills, delayed execution, regime splits, instrument subsets, bootstrap checks, and parameter neighborhoods.
- Track all trials, including failures, in an append-only ledger.
- Require reviewer signoff before promotion.

Promotion gates:

1. Research candidate.
2. Historical candidate.
3. Paper trading.
4. Live canary.
5. Scaled live.

Conservative first proof candidate:

- ETF or futures volatility-targeted trend strategy.
- Long-only ETF version: `SPY`, `QQQ`, `IWM`, `TLT`, `GLD`, and cash proxy.
- Monthly rebalance.
- Signal: close above 200-day moving average and 12-month return positive.
- Max 25% per asset, max 80% gross exposure, no shorting.

Best use:

- Build this proof harness before trusting any specific algorithm.

## Master Recommendation

Start with Caldera's harness, then test one simple candidate before implementing all complexity.

Recommended first build order:

1. Build Nautilus scaffold, data catalog, run ledger, and report exporter.
2. Run no-trade and benchmark smoke tests.
3. Implement Caldera's simple ETF trend proof candidate if daily ETF data is easiest to acquire.
4. Implement Borealis if intraday futures bars are available.
5. Implement Aurora once clean futures contract metadata and roll calendars exist.

## Readiness Verdict

The local machine has the Python/Nautilus pieces. The platform is not yet ready to prove a money-making algorithm because it lacks historical data, catalog, strategy code, configs, reporting, and a proof ledger.
