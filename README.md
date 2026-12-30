# Quantitative Research Plugin

A broker-agnostic bundle for disciplined systematic trading research: from hypothesis screening and forensic backtest auditing to statistical falsification, portfolio sizing, and live-execution reconciliation.

## Included Components

- **Skills**
  - `quantitative-research`: Staged research protocol with anti-overfitting gates, linked references for [backtest auditing](./skills/quantitative-research/references/backtest-audit.md) and [statistical falsification & portfolio sizing](./skills/quantitative-research/references/falsification-and-sizing.md).
  - `strategy-live-handoff`: Pre-live readiness verification, live quote-feed freshness checks, fill/fee accounting reconciliation, and live-vs-backtest drift tracking.
- **Agents**
  - `backtest-auditor`: Independent read-only auditor that reviews backtest code, notebooks, and strategy reports for look-ahead bias, metric bugs, cost errors, and overfitting before promotion.
