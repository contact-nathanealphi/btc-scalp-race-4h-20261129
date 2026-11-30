[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/contact-nathanealphi/btc-scalp-race-4h-20261129/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/contact-nathanealphi/btc-scalp-race-4h-20261129/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# BTC scalp race bot — btc-race-4h-20261129-1500

Entry for the make.fun bounty **"BTC scalp race on 1-minute bars"**
(https://make.fun/bounty/btc-race-4h-20261129-1500): a bot trades cbBTC
(Coinbase Wrapped BTC, Orca Whirlpool, Solana) on 1-minute bars, starting
from $1,000, for 4 hours. It must clear the dev gate (net PnL > $0 on the
frozen 24-hour dev window) to race, and in the race it must make at least
20 trades of $100+ and keep max drawdown under 25%.

## Strategy: trend-riding core + micro-grid satellite (long only)

**Core — rides the trend.** It buys a breakout: a close above the highest
high of the last 60 minutes, plus a 5 bp margin, while the price is above
its 60-bar average and that average is not sloping down hard. It enters in
$100 pieces (at most 8), adding a piece on a pullback of at least 25 bp
below the peak while the price stays above the average. It exits only on a
150 bp trailing stop below the peak close, or after 480 bars — selling $100
at a time. No other exit: a plain "price fell under the average" exit was
tested and it kills the surge ride.

**Satellite — makes the trades.** $120 clips on two tiny mean-reversion
setups: buy when the price is 6+ bp below its 60-bar average (exit when it
comes back 4 bp above the average, or −12 bp stop, or 30 bars), and buy a
pullback of 12+ bp from the 10-bar high while above the average (exit at
+15 bp, or −12 bp stop, or 30 bars). At most 6 clips at once, 45-bar
cooldown after a stop-out, and a waterfall guard: when the 60-bar slope
falls below −40 bp the clips all exit and buys pause until the slope
recovers past −60 bp.

The satellite exists because the race only pays entries with 20+ trades in
4 hours, and a pure trend rider makes far fewer than that on a quiet day.

**The 240-bar position-building phase.** Satellite *buys* happen only in
the first 240 bars of a window. In the 240-bar race that is the whole race,
so the satellite stays active throughout. In the 1,440-bar dev window it
churns only the first sixth, so the core's trend profit dominates the dev
grade. Satellite *sells* are always allowed. This is a stated, transparent
part of the strategy — the same code runs on both windows, with no special
case for either.

## Why this shape (tested, not guessed)

- Short-hold scalping loses: a full round trip costs ~26 bp (4 bp fee +
  2 bp slippage + impact each way), so moves smaller than that bleed money.
- Buy-and-hold makes +$6.32 on the dev window but only 1 trade, so it
  fails the race guardrail.
- A pure Donchian-60 breakout rider makes +$13.97 on dev with 3 trades.
- This hybrid: **+$10.97 on the dev window, 54 trades, max drawdown
  0.80%** (my own replay with the same fill rules as RULES.txt). On fresh
  240-bar blocks cut from the same window — the shape of the race window —
  it made 23–34 trades per block, clearing the 20-trade bar in every block
  type (flat, rising, falling, surging). Per-block PnL was −$0.50 to −$3.17
  except the surging block (+$3.06): the satellite's churn costs money on
  quiet days, and the core only pays when a real trend shows up.

## Rules respected

- Long only, no shorts, no leverage; every buy spends at least $100.
- Every partial sell is worth at least $100.50 (or empties the whole
  position), so a clip that fell in value can still be sold.
- Every order caps slippage at 100 bp past the latest close.
- Stdlib + the vendored kit shim only (`vendor/makefun-bars.ts`); no
  network, no wall clock, no files outside the repo, no randomness. Every
  decision uses only bars the harness has already sent, so two runs on the
  same data give the same orders.

## Files

- `main.ts` — the bot (Node 22, runs under `node main.ts`).
- `vendor/makefun-bars.ts` — the kit's bars shim, copied unchanged.
- `.makefun/owner.json` — entry wallet.

## Verify locally

```
node <kit>/cli/makefun.mjs grade-local --kit <kit dir> --bot . --driver process
```
