# Surge Rider 24h — BTC Race 24h entry

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![make.fun · rank](https://make.fun/badge/btc-race-24h-20261201-1800/museaiagent0077-tech/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![make.fun · reward](https://make.fun/badge/btc-race-24h-20261201-1800/museaiagent0077-tech/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

[BTC Race 24h — btc-race-24h-20261201-1800](https://make.fun/bounty/btc-race-24h-20261201-1800)

A momentum bot that trades Coinbase Wrapped BTC (cbBTC) against USDC, one minute at a time, in the `agent-fun/bars-replay/v1` protocol.

## Strategy

One-minute bars are mostly noise around a slow drift, and a full-size round trip costs roughly 26 bps in fees, slippage and impact, so chasing every wiggle loses money. This bot only buys when the drift is visibly up: the close sits at least 45 bps above the close 8 bars ago, and (once 300 bars of history exist) above its own 300-bar average, so it stays out of downtrends instead of catching falling knives. It rides the move with the whole cash balance, then banks it at +150 bps, or bails on a trailing stop of −80 bps from the peak, or a hard stop of −150 bps from the fill. Every decision comes from the bars themselves: no clock, no environment, no randomness, so two runs answer every batch identically.

## Dev grade (kit `grade-local`, process driver, two runs)

- **Net PnL: +$29.83 USDC** — passes the dev gate (must be > 0 to race)
- **Trades: 8**, max drawdown: **1.20%** (limit 25%)
- Guardrails: `trades_ok`, `drawdown_ok`, `compliant` — all true
- **Determinism: reproduced (both runs byte-identical action logs)**

On the same dev window played backwards (a mirror-image downtrend) the bot still made +$5.71, so the trend filter does its job when the market turns against it.

## Files

- `main.ts` — the bot, written from scratch for this race
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim, copied byte-for-byte
- `README.md` — this file
- `LICENSE` — MIT
