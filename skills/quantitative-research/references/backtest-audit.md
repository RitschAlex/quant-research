# Backtest Forensic Audit Checklist

Run through this checklist whenever reviewing, writing, or debugging backtest code — especially before trusting a strong result or explaining an unexpected drop in win rate or Sharpe.

## 1. Metric Integrity
- **Calendar-daily Sharpe, never active-trade Sharpe:** Annualize on the full calendar of trading days with `0.0` on flat days (`mean / std * sqrt(252)`). Multiplying active-only trade returns by `sqrt(252)` (or any fixed constant) inflates Sharpe as filters reduce trade count.
- **Max drawdown initial equity:** Always prepend `1.0` to the cumulative equity curve before `cummax()`. Without it, an initial losing streak is under-counted or missed.
- **Win rate ≠ expectancy:** Always pair win rate with mean/median return, profit factor, and skew. High win rates with negative skew often have near-zero or negative net expectancy.
- **Minimum sample & stability:** Report trade count `N`, year-by-year breakdown, and outlier-trimmed (`ExTop3`/`ExTop5`) expectancy.

## 2. Causality & Bar Boundaries
- **Signal → fill ordering:** A signal computed from bar `t` close cannot fill earlier than bar `t + 1` open. Never evaluate a condition on bar `t`'s `High`/`Low`/`Close` and anchor entry, stop, or target to bar `t`'s `Open`.
- **Verify bar timestamp convention:** Confirm whether timestamp `HH:MM` labels bar **open** or bar **close** before slicing entry/exit windows; a 1-bar misunderstanding silently shifts holding periods and introduces look-ahead.
- **Strictly causal estimators:** All rolling/EWMA means, standard deviations, quantiles, regression betas, and regime labels must be computed strictly on data `<= t - 1` (`.shift(1)`). Never normalize, z-score, fit cointegration, or train a regime model across the full sample.
- **Causality mutation check:** Perturb future bars after date `T` and assert all signals and positions `<= T` remain bit-for-bit identical.

## 3. Timestamps, Timezones & Calendars
- **UTC first, local second:** Parse and sort raw timestamps in UTC; perform bar flooring/resampling in UTC *before* converting to a local exchange timezone to avoid Daylight Saving Time (DST) ambiguous-time errors.
- **Explicit DST & exchange hours:** Never assume fixed UTC offsets for clock-anchored sessions (equity cash opens, closing auctions, regional fixes). Verify local exchange open/close hours per instrument rather than reusing one market's defaults across regions.
- **Holidays & half-days:** OTC/CFD feeds frequently print thin, wide-spread quotes on exchange holidays and early-close half-days. Account for local holidays and shortened sessions explicitly.

## 4. Execution, Stops & Cost Realism
- **Executable Bid/Ask fills:** When Bid/Ask bars exist, fill longs at `askOpen` → `bidOpen` and shorts at `bidOpen` → `askOpen`. Never add a synthetic spread estimate on top of Bid/Ask fills (double-counting).
- **Conservative gap-through stops:** Trigger long stops on `bidLow <= stop` with fill `min(stop, bidOpen)`; trigger short stops on `askHigh >= stop` with fill `max(stop, askOpen)`.
- **Full-window intrabar MAE & stops:** Evaluate stop hits and Maximum Adverse Excursion (MAE) across *every* bar in the holding window — never on sparse timestamp pivots that skip intermediate bars.
- **Signed slippage, not `.abs()` noise:** Measure directional close-to-open fill impact with sign preserved; taking `.abs()` turns symmetric tick bounce into overstated cost.
- **Overnight financing & carry:** Any position held across daily rollover must include swap/carry/borrow costs (including multi-day weekend/triple-swap rollovers where applicable).

## 5. Data & Pricing-Regime Hygiene
- **Order & deduplication:** Explicitly sort chronologically and deduplicate timestamps when loading or stitching split data files.
- **Historical pricing structural breaks:** Inspect median spread and quote precision over time. Brokers periodically change fee structures (e.g., unbundling wide spreads into tighter raw spreads plus explicit per-side commissions) or switch quote feeds. Report both:
  1. Historical fills as recorded (with accurate post-change fees applied from the exact regime-change date), and
  2. Constant current all-in cost applied uniformly across history so past and recent periods are comparable.
- **Vendor artifacts vs. real crashes:** Screen for corrupted quote blocks (scale jumps, zero prices, stale repeated prints, weekend/rollover spread spikes) without blindly discarding legitimate extreme macro moves.
- **Calendar vs. trading days:** Verify lookback windows (`252` trading days ≈ `365` calendar days, not `252` calendar days).

## 6. Mask, NaN & Verification Hygiene
- **NaN-as-loss trap:** Check that missing entry/exit bars are explicitly excluded or logged — never let `(returns > 0).mean()` silently count `NaN` rows as losing trades.
- **Walk-forward mask parity:** Apply the exact same validity and spread-cap masks inside training folds as in evaluation folds.
- **Consistent holiday gating:** When running fixed-cost sensitivity tests, continue gating illiquid/holiday days on the *raw* historical spread so holiday anomalies do not leak into the test.
- **Self-check on synthetic data:** For any non-trivial backtest engine, include a minimal synthetic assertion test covering: a normal winner, a stop-loss gap-through, a fee/cost boundary, a spread-gate skip, and a non-event/placebo day.
