# Hourly SOL/USDC Paper Trading Challenge (Dec 25) — entry

[![make.fun bounty](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/Richat1801/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc-entry/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/Richat1801/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc-entry/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

A deterministic hourly paper-trading bot for the `solana-bars-1h` replay
harness (7 Solana symbols, 1h bars, long-only, 25% max weight per symbol).

## Strategy

Dip-buying mean reversion with a trend fallback, tuned on the kit's dev
bars over rolling 72h windows:

- **Signal:** buy weakness — score `-(0.2·ret3h + 0.2·ret1h)` above a small
  threshold, sized by inverse 24h volatility with a concave sqrt transform,
  capped at 24% of equity per symbol.
- **Exposure** scales with market breadth (share of symbols up over 24h)
  and SOL's 24h trend.
- **Trend fallback:** in a rising tape with no dips, weights follow EMA
  trend strength instead of sitting in cash.
- **Risk/activity:** rebalance every 8 bars with a 3% deadband (fee drag
  control), +15% take-profit, targets halved after an 8% equity drawdown,
  an activity guard that keeps trade count above the 8-trade guardrail,
  and no fresh buys in the final 2 bars.

## Layout

- `main.py` — the bot (Python 3.13, standard library only, deterministic;
  no clock, network, or randomness in decisions).
- `vendor/makefun_bars.py` — the kit's `agent-fun/bars-replay/v1` shim,
  vendored unchanged.

## License

MIT — see `LICENSE`.
