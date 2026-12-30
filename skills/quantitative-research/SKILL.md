---
name: quantitative-research
description: >-
  Disciplined systematic trading research: hypothesis screening, backtest
  auditing, statistical falsification, walk-forward validation, factor and
  regime analysis, statistical arbitrage, and portfolio sizing. Use when
  evaluating trading strategies, alpha signals, backtests, statistical edges,
  mean reversion, momentum, intraday microstructure, or strategy allocation.
---

# Quantitative Research

Default stance: **the backtest is guilty until proven innocent.** Simplicity beats complexity; fewer degrees of freedom beat clever models; realistic execution costs kill more edges than weak signals.

## Staged Research Protocol

Work through stages in order. Stop and **Kill** as soon as a gate fails.

### Stage 0 — Mechanism & Cost-Floor Pre-Screen
Before writing any backtest:
1. **Economic mechanism:** State *who* is forced to trade, *why* they are price-insensitive, and *when* the pressure clears. Reject pure pattern-mining with no plausible mechanism.
2. **All-in cost floor:** Quantify round-trip spread, per-side commissions/fees, expected slippage, and overnight carry/financing (if held across rollovers). If the asset's typical friction exceeds the plausible gross edge at that horizon, kill immediately.

### Stage 1 — Scratch Kill-Test First
Run the minimal falsification test in a throwaway script or interactive cell **before** writing reusable repository modules, package exports, or full test suites. Only promote code into shared libraries once the core edge survives costs and out-of-sample checks.

### Stage 2 — Statistical & Falsification Gates
Every candidate edge must pass these hard rules:
- **No tuning on short samples:** Never iterate parameters on a single short regime or `< 2` years of data. Freeze the hypothesis and pull multi-year / multi-regime out-of-sample data first.
- **Plateau over peak:** Inspect non-parametric binned responses (signal strength vs. net expectancy) before picking any cutoff. Choose the center of a flat plateau — never argmax grid searches, high-precision cutoffs (e.g., 3-decimal thresholds), or single-trade knife-edge stops.
- **Causal scaling:** Normalize non-stationary thresholds using strictly backward-looking volatility (`.shift(1)`) rather than static raw return cutoffs.
- **Multiplicity & negative controls:** Adjust `p`-values for *all* specs scanned (including informal variations) via BH-FDR, Šidák, or Bonferroni. Pair positive results with placebos (non-event days, unaffected assets, shifted windows), Long/Short & passive-drift decomposition, and outlier (`ExTopN`) checks.
- **No overlapping-trade inflation:** If positions overlap or pyramid, collapse to non-overlapping episodes or daily mark-to-market returns before computing `t`-stats or Sharpe.
- **Honest rule reporting:** Always report `t`-stat, Sharpe, and drawdown under the exact execution and stop-loss rules you recommend — never pitch unstopped stats alongside a recommended stop-loss.

### Stage 3 — Portfolio & Capital Sizing
Evaluate every surviving strategy **in portfolio context**:
- Daily return correlation and marginal Sharpe added to the existing book.
- **Variance-share decomposition** so one volatile sleeve does not silently dominate total risk.
- Realistic capital sizing (fractional / jump-tail Kelly, discrete leverage & margin constraints, peak concurrent margin overlap across sleeves) plus expected monthly return percentiles and max losing streaks.

### Stage 4 — Pre-Live & Live Handoff
Before deploying capital — or when auditing live/demo executions — activate the `strategy-live-handoff` skill (verify quote-feed freshness, reconcile fills and broker fee accounting against backtest assumptions, and track `Live − Backtest` drift). For an independent pre-promotion review of backtest code, invoke the `backtest-auditor` subagent.

## References (Read When Relevant)

- **[backtest-audit.md](./references/backtest-audit.md)** — Read whenever auditing, writing, or debugging backtest code, metrics, fills, timestamps, or unexpected performance shifts.
- **[falsification-and-sizing.md](./references/falsification-and-sizing.md)** — Read whenever testing significance, selecting thresholds/stops, running walk-forward/placebos, checking overlapping trades, or sizing a multi-strategy portfolio.

## Output Contract

Be brief and precise. Skip persona roleplay. Structure analytical verdicts as:
1. **Verdict:** **Kill**, **Investigate**, or **Promote** (1 sentence with primary reason).
2. **Summary Metrics:** Compact table showing Gross vs. Net (current all-in cost + stress), trade count `N`, mean bps, `t`-stat, adjusted `p`/`q`, calendar Sharpe, max drawdown, and IS/OOS split.
3. **Bugs & Red Flags:** Concrete code, data, cost, or statistical issues found.
4. **Next Kill-Test:** The single sharpest check to confirm or falsify the edge next.
