---
name: strategy-live-handoff
description: >-
  Bridge a validated trading strategy from backtest to live execution and audit
  live/demo fills. Use when preparing a strategy for deployment, checking live
  market-data feeds, reconciling live trades against backtest expectations, or
  diagnosing live execution slippage and broker fee discrepancies.
---

# Strategy Live Handoff & Reconciliation

Backtests assume clean feeds, instant quotes, and exact fills. Use this protocol before going live and when reviewing initial demo or real executions.

## 1. Pre-Live Readiness Gate
Verify these operational invariants before deploying capital:
- **Exact rule parity:** Signal timestamps, timezone/DST handling, entry/exit clocks, and stop-loss calculation match the validated backtest exactly (no candle-interval mismatch or stale-open anchor).
- **Broker constraints:** Confirm instrument ID/symbol, allowed direction (long/short), discrete leverage tiers, mandatory stop-loss rules, minimum order size, and margin buffer under peak concurrent sleeve overlap.
- **Calendar & event hygiene:** Handle exchange holidays and early-close half-days explicitly. Any scheduled macro-event skip list (e.g., central-bank rate decisions) must stay **in-sample** during historical backtests and be applied conservatively in live scheduling.
- **Order safety:** Enforce a pre-trade max-spread gate, finite HTTP/socket timeouts, explicit error handling (never treat an auth or network error as a stop-loss hit), and idempotent close logic.

## 2. Mandatory Live Feed-Freshness Probe
Never trust a quote endpoint without measuring its latency and caching first:
1. Log the quote's server timestamp alongside local UTC wall-clock time across several consecutive polls/frames.
2. Verify quotes move tick-by-tick and are **not** CDN-cached or delayed (stale REST snapshots silently create chase slippage and distort range/breakout highs and lows).
3. For streaming/WebSocket feeds, handle heartbeats/non-JSON frames, partial delta updates (retain last valid bid/ask independently), and clean socket teardown on reconnect.

## 3. First-Trades Forensic Reconciliation
After the first live or demo trades, reconcile against same-day historical bar data:
1. **Quote & level match:** Compare live recorded signal levels (e.g., opening range high/low, entry trigger) against historical bars (`bps` discrepancy).
2. **Fill slippage:** Compute signed `Live − Backtest` bps separately for entry, stop-loss, and time exit.
3. **Fee & P&L accounting proof:** Verify directly from execution records whether `(close_rate - open_rate) * units * direction` equals reported `net_profit` or differs by external commissions/fees — never guess whether broker fee fields are informational or deducted.

## 4. Ongoing Monitoring & Discipline
- **Envelope check:** Compare rolling live returns, win rate, and losing streaks against the backtest's historical monthly percentiles and expected max streak before concluding the edge is broken.
- **No reactive overfitting:** Never widen/remove stops, shift timing leads by seconds, or alter thresholds in response to 1–3 losing trades. Only intervene on confirmed execution bugs, broken feed latency, structural cost increases, or statistically sustained live-vs-backtest divergence.

## Output Format
Be brief and precise:
1. **Readiness / Audit Verdict:** Ready / Blocked / Execution Drift.
2. **Reconciliation Table:** Trade date, side, live vs. backtest entry/exit, signed `Live − BT` bps, verified fees.
3. **Actionable Fixes:** Only confirmed execution, feed, or accounting discrepancies.
