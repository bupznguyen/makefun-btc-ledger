# BTC Ledger Bot — Diversified Buy-and-Hold with Two Exits

[![BTC Ledger: Trade 14 Assets, Keep the Most BTC](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/bupznguyen/makefun-btc-ledger/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/bupznguyen/makefun-btc-ledger/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

Entry for [BTC Ledger: Trade 14 Assets, Keep the Most BTC](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) on [make.fun](https://make.fun).

## What it does

The bot starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on 15-minute candles. It buys 33% of total holdings in each of the three assets on its first line for that asset (99% invested), then holds — and only ever sells to stop a loss:

- **Per-asset trailing stop (8%)**: sell the whole position when an asset's close falls 8% below the highest close since entry.
- **Whole-book drawdown guard (5%)**: the bot keeps its own exact integer ledger of total holdings; if equity falls more than 5% below its peak, it liquidates everything and never buys again.

No re-entry, no momentum chasing, no randomness. Fifteen-minute momentum loses here: on the practice window the house momentum baseline churned 440 trades and finished at 0.62 BTC, while this bot finished at 1.08 BTC with 3 trades. See [STRATEGY.md](STRATEGY.md) for the full reasoning and backtest numbers.

## Run

```sh
node main.ts
```

Reads one JSON candle per line on stdin (`{"asset","t","open","high","low","close","volume"}`), writes exactly one decision per line on stdout (`{"action":"hold"}` or `{"action":"buy","pct":33}` / `{"action":"sell","pct":100}`). Node 22+ runs the TypeScript directly; standard library only, deterministic.

## Files

- `main.ts` — the bot (entrypoint).
- `STRATEGY.md` — how it decides, with backtest results.
- `LICENSE` — MIT.
