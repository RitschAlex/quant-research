# Statistical Falsification & Portfolio Sizing

Use this guide when testing whether a strategy's edge is real, choosing robust parameters, or sizing sleeves inside a multi-strategy portfolio.

## 1. Parameter Discipline & Plateau Selection
- **Degrees of freedom:** Prefer 0–2 parameters; every parameter must have an economic rationale and survive `±20%` perturbation without collapsing expectancy.
- **Inspect the response curve first:** Before choosing a threshold, bucket observations into 5–6 non-overlapping bins of the causal signal (e.g., `|z|`) and inspect `N`, win rate, mean net bps, and `t`-stat per bin.
  - **Real edge:** Net expectancy rises roughly monotonically or crosses zero at a clear physical/cost inflection.
  - **Noise / overfit:** Expectancy spikes erratically in one isolated bin.
- **Pick the plateau, never the argmax:** Select a clean round value near the center of the widest stable plateau in calendar-daily net Sharpe. Reject multi-decimal tuned thresholds and single-trade knife-edge stops.

## 2. Multiple Testing & Hidden Trials
Every chart inspection, filter tweak, asset scan, and rejected variant counts as a hypothesis test (`M` total trials).
- **Adjust significance across `M`:** Report Benjamini-Hochberg FDR `q`-values across multi-spec grids (e.g., `scipy.stats.false_discovery_control`) and Šidák/Bonferroni bounds for headline single-cell claims.
- **Track rejected trials:** Keep a running count of tested instruments, timeframes, and filters so the final survivor is judged against the true search space, not `M = 1`.

## 3. Falsification & Placebo Suite
Strong edges survive deliberate attempts to break them:
- **Event vs. non-event placebo:** For calendar, session, or fix-window strategies, run a Welch two-sample `t`-test comparing event days against identical-clock non-event days (e.g., mid-month vs. month-end, non-fix vs. fix days).
- **Natural experiments:** Use exchange holidays, DST calendar mismatches between regions, or scheduled macro-event vs. non-event splits to isolate the hypothesized driver from coincidental time-of-day flows.
- **Cross-asset replication & negative controls:** Replicate out-of-sample on economically related instruments with frozen parameters, and verify an unrelated control instrument shows ~0 excess return.
- **Return decomposition:** Split Long vs. Short performance, subtract passive benchmark drift or common factor exposure (market, carry, duration, FX USD factor), and test `ExTop3` / `ExTop5` to ensure gains are not driven by a handful of outliers.
- **Decay audit:** Inspect rolling or year-by-year gross and net expectancy. A real mechanism whose recent realized edge has structurally compressed below transaction costs should be killed or benched, not averaged over older years.

## 4. Overlapping & Pyramided Trades
When multiple trades hold overlapping windows or pyramid into the same move, raw per-trade `t`-stats suffer severe autocorrelation / pseudo-replication.
- **Audit check:** Compare trade count against distinct non-overlapping episodes and inspect max concurrent open positions.
- **Fix:** Recompute significance on **non-overlapping episodes** or **equal-notional daily mark-to-market (MTM) returns** before drawing conclusions.

## 5. Walk-Forward & Out-of-Sample Protocol
- **Chronological split:** Reserve an untouched multi-year / multi-regime OOS period (covering calm, trending, and high-volatility/drawdown regimes) before iterating design choices.
- **Expanding / rolling walk-forward:** Select parameters strictly inside each training fold (with full causality and validity masks), stitch OOS daily returns, and inspect **parameter stability across folds** alongside OOS calendar Sharpe. Unstable parameters across folds indicate noise fitting even if stitched returns look positive.

## 6. Cost Sensitivity Ladder
Never report performance at a single optimistic friction assumption. Always present a ladder:
1. **Gross (`0` cost)** — verifies whether any gross microstructure/economic effect exists.
2. **Current All-In** — realistic live spread + per-leg commissions/fees + carry.
3. **Stress (`+0.5`, `+1.0`, `+2.0 bps` extra slippage)** — measures margin of safety against real-world execution drag and wider live spreads.
4. **Capacity check (when relevant):** Cap position size relative to average liquidity/volume and model nonlinear impact for illiquid instruments or larger capital bases.

## 7. Portfolio Construction & Capital Sizing
- **Marginal contribution:** Evaluate every candidate alongside the live book — report pairwise daily correlation, combined calendar Sharpe, combined max drawdown, and CAGR delta. Uncorrelated sleeves (`|r| < 0.2`) often improve risk-adjusted returns more than higher-Sharpe correlated additions.
- **Variance-share decomposition:** For portfolio weights $w$ and covariance matrix $\Sigma$, compute each sleeve's risk share:
  $$\text{VarShare}_i = \frac{w_i (\Sigma w)_i}{w^\top \Sigma w}$$
  Rebalance weights if one sleeve consumes disproportionate portfolio variance (e.g., `> 85%`) and degrades combined Sharpe.
- **Tail-aware sizing:** Do not deploy full Gaussian Kelly on fat-tailed or jump-prone strategies (central-bank shocks, gaps, flash moves). Size via fractional Kelly or explicit worst-historical-tail / stop-loss drawdown caps.
- **Broker margin & concurrent overlap:** Map target notional exposure to the venue's discrete leverage tiers (`margin = equity * target_exposure / leverage`), leave explicit margin buffer against closeout rules, and verify **peak concurrent margin usage** across sleeves whose holding windows overlap.
- **Psychological & variance envelope:** Before going live, print the historical distribution of monthly returns (min, p10, median, p90, max) and expected maximum losing streak so normal variance is distinguishable from strategy breakdown.
