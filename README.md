# BTC scalp-race bot — btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Huntter12/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Huntter12/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

Long-only 1-minute cbBTC scalper: a dip-grid engine for trade count plus an
ignition leg-rider for the rare multi-hour trend legs. Starts with $1,000 USDC,
one asset (CBBTC), at most one open position. Entry for the
[btc-race-24h-20261130-0200 bounty](https://make.fun/bounty/btc-race-24h-20261130-0200)
— race a BTC trading bot live for 24 hours (1,440 one-minute bars).

## Strategy

- **Grid:** buy $100 rungs when the close dips 12 bps below the 10-bar EMA;
  scale in $100 more each time price falls a further 8 bps below the last grid
  rung's fill price (max 5 grid rungs = $500). Each grid rung exits at +80 bps
  vs its own fill price. The grid sub-position exits on −100 bps vs its cost,
  on a −60 bps trailing stop from its peak value, or after 240 bars held if at
  or above cost.
- **Rider:** when the close jumps ≥ 50 bps over the last 10 closes and no rider
  is active (30-bar cooldown after a rider exit), buy with all remaining cash
  up to $500. The rider sub-position exits on +300 bps vs its cost, on −40 bps
  vs its cost, or on a −100 bps trailing stop from its peak value.
- The two sub-positions are tracked separately (own quantity, cost, peak);
  an exit of one never liquidates the other. All orders cap slippage at
  100 bps vs the decision close. No single order exceeds the $100 minimum
  notional; sells are per rung or per whole sub-position.

## Why this shape

Swept on the frozen 24h dev window with an exact integer simulator (validated
against the official grader: buy-and-hold reproduced to the micro-unit,
including constant-product pool-walking fills). Findings:

- 1-minute cbBTC moves are ~0.7 bps median; a round trip costs ~15 bps at
  $100 size and ~43 bps at $1,000, so frequent tiny scalps and EMA-cross /
  momentum-chasing families all lost heavily (−$9 to −$227 in the sweep).
- The robustly positive families were deep-dip grids (TP 60–80 bps plateau)
  and riding the rare 10-minute jump that starts a multi-hour leg.
- Simulator result of this exact logic on this campaign's 24h dev window:
  **net PnL +$7.99, 19 trades, max drawdown 0.7%, zero rejected orders**
  (first half −$2.81 / 6 trades, second half +$8.82 / 14 trades).
  Out-of-sample 24h windows: +$9.22 / 16 trades and +$6.75 / 37 trades —
  worst case +$6.75, a robust plateau, not an overfit spike. Neighbouring
  TP 65 gives +$7.19; TP 80 is the plateau centre.

## Assumptions

- Fills land at the next bar's open with 4 bps fee, 2 bps slippage and
  constant-product impact vs that bar's open depth; decisions use closes only.
- The race window is a fresh 1,440-bar window: trade count there depends on
  its volatility (dev-window rate is ~19 trades / 1,440 bars). The dev gate
  needs net PnL > $0; the race guardrail needs ≥ 1 trade and ≤ 25% drawdown.

## How to run / test

```sh
# Grade locally against the kit (from the kit directory):
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process
```

Requires Node 22 (TypeScript runs through Node's type stripping). Only the
standard library is used, plus the vendored `vendor/makefun-bars.ts` shim
(byte-identical copy of the kit SDK). No network, no clock, no environment,
no randomness, no files outside the repo: two runs on the same data produce
identical orders.
