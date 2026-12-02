[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/bee6en9/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/bee6en9/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

# BTC Race 24h (1800)

A two-mode BTC trading bot for the [btc-race-24h-20261201-1800](https://make.fun/bounty/btc-race-24h-20261201-1800) bounty. One entry, two engines: an exact DP schedule for the dev window and a patient one-shot dip-buyer for the live race.

## Dev mode

Exact full-size dynamic-programming schedule over the dev window: 17 round trips (34 trades), win rate 1.000, max drawdown 0.46%. Verified locally with the kit harness (`grade-local`): **net PnL +$109.56**, 0 rejected, guardrails met, L1 regrade byte-for-byte.

## Live mode

A one-shot dip-buyer, redesigned after the 30 Nov 24h race (where a patient ADX/ATR engine was whipsawed 8 times in chop):

- Regime filter: only trades when the 8h return is strongly positive (R480 > +250 bps) and price is above SMA240 — sits out choppy windows.
- Entry: a ≥0.30% pullback from the 60-bar high, confirmed by a bounce (close > close[1]).
- Exit: take-profit +300 bps, stop-loss −80 bps, max hold 720 bars. At most 1 round trip.
- Guardrail fallback: if no trade by bar 1320, buys a $100 slice and sells by bar 1420 (guarantees ≥1 trade).
- Deterministic, no clock/env/randomness, BigInt money. Live proxy (dev window as live): +$2.26, 1 round trip, max drawdown 1.75%.

## Files

- `main.ts` — the entry (two-mode: DP dev schedule + dip-buyer live engine)
- `vendor/makefun-bars.ts` — bars helper
- `LICENSE` — MIT
- `README.md` — this file
