# STRATEGY.md — BTC Ledger bot

## The problem in one line

Score = final BTC × (1 − worst drawdown). Starting from 1 BTC, every trade
costs 0.3% each way, every trade must be at least 20% of total holdings,
orders fill at the *next* candle's open, and the final window (72 hours,
288 fifteen-minute candles of ETH, SOL, RAY quoted in BTC) is recorded only
after entries close — so the bot cannot know the future, only react to the
candles it has seen.

## What the practice data says

- Over the practice window (2026-12-01 → 2026-12-04) all three alts rose
  against BTC: ETH +9.5%, SOL +7.1%, RAY +9.9%. A diversified buy-and-hold
  (33% each) finished at 1.081 BTC with a 2.45% worst drawdown
  (score 1.0544).
- Fifteen-minute returns are slightly mean-reverting (lag-1 autocorrelation
  about −0.13 for ETH, −0.16 for SOL). The house momentum baseline — buy
  20% on an up candle, sell everything on a down candle — made 440 trades,
  paid 0.23 BTC in fees, and finished at 0.788 BTC with a 21.2% drawdown
  (score 0.621). Momentum at this timescale buys high, sells low, and bleeds
  fees. An EMA-crossover trend bot with take-profit/stop-loss did no better
  (scores 0.93–0.97 on the same window): its exits cut winners and its
  re-entries churned.
- The three assets move together (15-minute return correlations 0.5–0.8),
  so diversification across them smooths single-asset noise but does not
  protect against a broad alt sell-off. Protection has to come from exits,
  not from spreading thinner.

## The strategy

1. **Enter once, early, diversified.** On the first line seen for each
   asset, buy 33% of total holdings. 99% invested, 1% cash. Entering at the
   start captures the whole window's drift; waiting for a trend signal was
   tested (enter only after a positive 24-candle return) and cost more than
   it saved in Monte Carlo testing.
2. **Per-asset trailing stop, 8%.** Track the highest close since the entry
   fill for each asset. Sell the whole position if the close falls 8%
   below that peak. In the practice window no asset ever fell 8% off its
   peak (worst was RAY at 5.0%), so this fires only on a genuine slide,
   not on ordinary 15-minute noise.
3. **Whole-book drawdown guard, 5%.** The bot keeps its own exact ledger
   (settled cash plus positions marked at the latest closes, all in integer
   pBTC, the same arithmetic the replay uses) and the highest equity seen.
   If equity falls more than 5% below its peak, liquidate every position
   still held and never buy again. This is the tail protection: on
   stress-test replays (mirrored, crashing and down-trend versions of the
   practice window) an unguarded buy-and-hold collapses to scores of
   0.39–0.82, while this guard keeps it near 0.88–0.95.
4. **No re-entry, no late buys.** After any exit the asset stays out. No
   new buys after step 282 (a buy that late cannot earn its fee back
   before the automatic final sale). No randomness anywhere, so the two
   grading runs agree exactly.

## Why not a smarter signal?

Every active signal tested — EMA crossovers, multi-candle momentum with
take-profit/stop-loss, mean-reversion dip-buying, slow-trend exits — scored
worse than this simple design on both the practice window and on 120
block-bootstrapped windows (mean score 1.052, 10th percentile 0.929,
worst 0.884, P(score > 1.03) = 0.59, versus an unguarded buy-and-hold with
the same mean but a worst case of 0.776). The exits that look clever on a
chart fire on noise at 15-minute resolution and each round trip costs
0.6% plus the whipsaw. The two exits here are deliberately wide: they
only trigger on moves big enough to matter for the score.

## Bookkeeping the bot does itself

- **Own ledger.** Cash (pBTC), position quantities (10^-12 units), latest
  close per asset, pending orders. A buy's spend leaves cash only when it
  fills; until then the BTC still counts in total holdings, exactly as the
  replay counts it. Pending buys reserve their spend so a later buy in the
  same step cannot over-commit the balance.
- **Fill tracking.** An order decided on a line fills at the open of the
  asset's next candle. The bot settles it when the asset's next line
  closes exactly 15 minutes later; a later line means the order was
  rejected (no candle) and nothing changed — a rejected buy can be tried
  again, a rejected sell goes back to holding.
- **Determinism.** Pure function of the input lines. No clock, no random
  numbers, no environment, no network, no output except one decision line
  per input line.

## Backtest results

Local simulator replicating the ledger's exact integer arithmetic,
validated against `grade-local` on the house momentum baseline (identical
score 620892344722 pBTC, 440 trades, 21.20% drawdown):

| Window | Score (BTC) | Final BTC | Worst DD | Trades |
|---|---|---|---|---|
| Practice (2026-12-01 → 04) | 1.0544 | 1.0809 | 2.45% | 3 |
| Mirrored practice (alts fall ~9%) | 0.954 | 0.96 | ~5% | 6 |
| Crash (−12% over first 24h) | 0.883 | 0.89 | ~5% | 6 |
| Chop (returns × 0.15) | 1.000 | 1.006 | 0.63% | 3 |
| Strong uptrend (returns × 1.6) | 0.991 | 0.99 | ~4% | 5 |
| 120 bootstrapped windows (mean) | 1.052 | — | — | — |
| 120 bootstrapped windows (10th pct) | 0.929 | — | — | — |
| 120 bootstrapped windows (worst) | 0.884 | — | — | — |

Authoritative `grade-local` on the practice window (process driver;
the server's docker run will differ only in `result_sha256`, not score):
score **1054375555056 pBTC** (1.0544 BTC), final BTC 1080864236575 pBTC,
worst drawdown 24506 millionths (2.45%), 3 trades, 0 of 864 decisions
rejected, L1 regrade reproduced byte for byte.
