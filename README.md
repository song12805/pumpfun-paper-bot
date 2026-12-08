# Pump.fun Paper Bot — Survivor Rider

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/song12805/pumpfun-paper-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/song12805/pumpfun-paper-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for make.fun's **Pump.fun 6H Paper Bot Sprint**
(free entry, top 3 share $2 USDC), scored by the house `pumpfun-replay` template
on a 6-hour pump.fun replay, ranked by net PnL. No real funds, no network,
no clock, no randomness: the bot is a pure function of the replay batches.

## Strategy

**Survivor rider** — buy only launches that have already proved real demand,
then let the rare runner pay for the many small losers. See [STRATEGY.md](STRATEGY.md)
for the full write-up and backtest numbers.

- **Entry:** a coin qualifies only within 1000 slots of creation, with at least
  **2 SOL of real SOL** in its curve and the creator not yet sold. Stake
  **0.1 SOL** per coin, at most 5 open positions (harness cap).
- **Exits:** no fixed take-profit; **-40% hard stop**; **trailing stop** armed
  once the position is up +50%, exiting on a -40% fall from its peak; exit at
  once if the creator sells while held; the harness closes the rest at
  completion / window end.
- **What it does not do:** no pyramiding, no stale/age exits, no slot cycling.
  On the dev window every attempt to trade more coins (stale exits, max-hold
  caps, zombie exits, looser filters) turned a positive bot deeply negative —
  each extra trade loses money on average; the whole edge is holding 1–2 runners.

## Local backtest (kit dev window, 24h)

Official `grade-local --driver process` (real harness engine, 2026-12-08):
**net PnL +0.779 SOL** (return 7.79%, 90% interval -0.47..+2.36 SOL), 320 fills
over 76 coins, 76 round trips, win rate 22.4%, max drawdown 0.032, 0 rejected,
8 failed txs; guardrails met on the dev window; L1 regrade reproduced byte for
byte (deterministic). Fees 0.117 SOL curve + 0.035 SOL tx; at 2× fees net is
still +0.619 SOL. Three coins made 75% of the gains — the edge is fat-tailed.

Pilot-sim cross-check across four failed-tx keys:

| failed-tx key | net PnL | trips | wins | max drawdown |
|---|---|---|---|---|
| 11 | +0.73 SOL | 76 | 17 | 0.035 |
| 22 | +0.77 SOL | 76 | 17 | 0.032 |
| 33 | +0.58 SOL | 76 | 17 | 0.033 |
| 44 | +0.73 SOL | 74 | 16 | 0.039 |

Six-hour slices of the same window are mostly negative (-0.10 to -0.24 SOL,
one +0.34) and trade ~16 coins in the 05:45–11:45 UTC-equivalent slice, so the
20-coin guardrail and a positive final-window PnL are both real risks on the
unseen 6h final window. This was the best of ~500 backtested parameter
combinations (sniper / momentum / reversion pilots, filter sweeps, trailing-stop
sweeps, multi-key validation); the entry is free, so it is worth the shot.

## Layout

- `main.ts` — entrypoint: `node /bot/main.ts` (Node 22.18+).
- `strategy.ts` — the bot: entry filter + trailing-stop exits.
- `vendor/makefun-bot.ts` — the kit's protocol SDK shim, unchanged.
- `STRATEGY.md` — strategy, research log and backtest detail.

## Attribution

The execution engine in `strategy.ts` is adapted from the competition kit's
own pilot sniper (`baselines/pilot/sniper/strategy.ts`, MIT License,
Copyright (c) 2026 kek-kek-kek), retuned by local backtesting; the idea of
confirmed-trend entries with a trailing-stop exit comes from the author's
BTC Ledger bot for make.fun. The protocol shim is the kit's
`sdk/ts/makefun-bot.ts`. License: MIT (see `LICENSE`).
