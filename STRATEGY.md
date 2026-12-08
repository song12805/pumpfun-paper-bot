# Strategy: Survivor Rider

## Competition

Pump.fun 6H Paper Bot Sprint (`u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8`):
free entry, $2 total (#1 $1.00 / #2 $0.60 / #3 $0.40), deadline 2026-12-09 05:45 UTC.
Harness `pumpfun-replay/v2`, template `pumpfun-forward-6h`, ranked by net PnL
(lamports). Capital 10 SOL paper. Caps: max 5 open positions, max order 100 bps
of real reserve, max 16 orders/batch, 2-slot latency, fees 95 bps protocol +
30 bps creator fallback + 5,000 base + 100,000 priority lamports per tx,
failed tx 200 bps. Guardrails: a round trip of ≥0.01 SOL on each of ≥20 coins,
max drawdown ≤50%. Prize needs net PnL > 0 SOL after every fee. Final window:
6h of fresh pump.fun data from 2026-12-09 05:45 UTC; entries are executed twice
and the two action logs must match byte for byte (deterministic).

## What the data said

Dev window (2026-11-02 03:09 UTC – 2026-11-03 03:09 UTC, 128,058 events,
1,222 sampled mints):

- Only 35/1,222 coins complete (2.9%), all at exactly 85.0 SOL real reserve.
- Coins reaching 5 SOL real reserve: 544, 6.4% complete, median max multiple
  2.08× from launch; 10 SOL: 358, 9.8%, 2.66×; 20 SOL: 163, 21.5%, 4.93×;
  40 SOL: 76, 46.1%, 13.81×. The payoff is fat-tailed: a few 5–20× runners
  pay for many small losers.
- Buying at 5 SOL real reserve, the median multiple after entry is only
  1.40× and the median end multiple 0.71× — even "proven" coins mostly fall
  back. Only ~15% reach 3× after entry. A tight take-profit caps the winners
  that matter; a wide trailing stop is what lets a runner pay.
- Round-trip cost is ≈2.7% of stake (1.25% curve fees each way + 105,000
  lamports tx per order), so every cycle must clear ~3% just to break even.

## What was tried (all on the dev window, pilot sim, fail key 11 unless noted)

| Approach | Net PnL (SOL) | Notes |
|---|---|---|
| House equal-weight baseline | -0.019 | only 5 fills; fails 20-mint guardrail |
| Momentum pilot (default) | -9.39 | 410 fills, 80 trips, drawdown 0.95 |
| Momentum, small stake, no pyramid | -0.72 | 261 trips, 15–18% win rate |
| Reversion pilot (default) | ≈ -4.0 | consistent across fail keys |
| Sniper pilot, quick TP +15% / SL -12% | -0.49 | 354 trips, 12.7% wins |
| Sniper, strict filters (≤2 buyers, ≥2 SOL) | -0.14 | 109 trips, 21% wins |
| Survivor: buy ≥2 SOL, hold to end, no exits | -0.02 | only 5 coins (5-position cap starves) |
| **Survivor + wide trailing stop (chosen)** | **+0.58 to +0.77** | **74 trips, 15–16 wins, dd ~0.04** |
| Same, with stale exits (200–2000 slots) | -2.5 to -3.4 | 420+ trips; churning loses |
| Same, with max-hold caps (5k–20k slots) | -0.7 to -3.9 | cuts winners |
| Same, with zombie exit (≥10k slots, <+20%) | -1.4 to -2.0 | 319 trips; freed slots just lose more |

## Chosen parameters (`strategy.ts` DEFAULT_PARAMS)

- Entry: age ≤ 1000 slots, real reserve ≥ 2 SOL, creator not sold, stake 0.1 SOL.
- No fixed take-profit (`tpBps` off), no partial take-profit.
- Hard stop -40% (`slBps` 4000).
- Trailing stop: arms at +50% (`trailArmBps` 5000), exits on -40% from peak
  (`trailBps` 4000).
- Exit at once if the creator sells while held (`exitOnDevSell`).
- No max-hold, no stale exit, no adds/pyramiding. Order splitting stays at the
  pilot default (`fillTarget` 300): reverting it to 0 was tested and made the
  bot worse and less robust across fail keys (+0.11 / +0.76 / +0.76 / -0.17 vs
  +0.73 / +0.77 / +0.58 / +0.73), because a split sell that partly fails lets
  the remainder keep riding a winner.

## Validation of the chosen bot

Official `grade-local --driver process` (real harness engine): **net PnL
+0.779 SOL**, 320 fills over 76 coins, 76 round trips, win rate 22.4%, max
drawdown 0.032, 0 rejected, 8 failed txs; guardrails met on the dev window;
L1 regrade reproduced byte for byte. At 2× fees net is still +0.619 SOL.
Three coins made 75% of the gains.

Full 24h dev window, four failed-tx keys (11/22/33/44): **+0.73 / +0.77 /
+0.58 / +0.73 SOL**, 74–76 trips, 16–17 wins, max drawdown 0.032–0.039,
0 rejected. Six-hour slices: -0.15 / -0.16 / -0.15 / -0.12 SOL; the
05:45–11:45 UTC-equivalent slice trades 16 coins and nets -0.10 SOL. Honest
read: on a 6h window the bot is a lottery ticket on catching 1–2 runners —
expected value is positive over 24h but a single 6h slice is usually slightly
negative. It is the best of ~500 tested combinations, and the entry is free.

## Risks

- **20-coin guardrail:** the bot trades ~16 coins in the final-equivalent
  6h slice, below the 20-coin bar; entries missing the bar rank below every
  entry that meets it. No tested way to add coins without losing money.
- **Final-window variance:** a 6h window has ~300 fresh coins; catching a
  runner is roughly a coin flip.
- **Failed transactions:** the harness randomly fails ~2% of txs (200 bps);
  results move ±0.1–0.2 SOL across fail keys, but the chosen config stays
  positive on all four keys tested.
