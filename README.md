# Cash-Guarded Dual-Engine Pullback Rotation

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/oxrhein/free-sol-hourly-tidy/rank.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/oxrhein/free-sol-hourly-tidy/reward.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)

Offline deterministic hourly Solana strategy for the bars-replay/v1
harness. Cash is the default position; capital only leaves cash on a
causal pullback signal, deepest first, at most four names at once.

- Washout core: down at least 4.5% over 24 hourly bars AND at least
  2% over the last 8, or a 4%-in-4-bars capitulation below the
  24-bar mean. Ranked by a blended 60/40 washout score.
- No shallow dip tier: graded on the dev window, a -2.5%/8h dip
  tier filling free slots cut net PnL by over two thirds, so free
  slots stay in cash.
- Segment schedule: half size / at most two names for the first 12
  bars, full deployment bars 12-64, no fresh entries after bar 64
  of the 72-bar window.
- Exits: +4% take-profit, -7% stop, 2.5-point trailing give-back
  armed at +3%, 36-bar stale exit, 6-bar cooldown after a sale.
- Momentum rider: if nothing has pulled back but the universe
  median 24-bar return is above +4%, buy the strongest name once.
- Guards: 25% weight cap, pool impact trimmed to 100 bps, 400 bps
  buy / 600 bps sell slippage bounds. No clock, no randomness, no
  lookahead: orders decided on bar k fill at bar k+1's open.

Run: `python3 main.py` speaks the bars-replay/v1 line protocol on
stdin/stdout via the vendored SDK in `vendor/makefun_bars.py`.
