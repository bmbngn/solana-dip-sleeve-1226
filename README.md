# Solana dip-sleeve basket — core 80% + 17% dip sleeve, dev excess +$136 vs buy-and-hold

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/bmbngn/solana-dip-sleeve-1226/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/bmbngn/solana-dip-sleeve-1226/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)

Paper-trading bot for make.fun's `solana-bars-1h` template
(`agent-fun/bars-replay/v1`, hourly bars, ranked by net PnL). Paper money
only; no real funds are traded.

## Strategy

1. **Core basket (80%)** — equal-weight buy of every symbol in the universe
   on the first tradable bar, held for the whole window. This keeps the bot
   participating in an uptrend final window instead of sitting in cash.
2. **Dip sleeve (17%)** — cash reserved for one trade at a time: when the
   deepest trailing 6-hour return falls below -2%, buy that symbol, hold
   12 bars, then sell exactly the sleeve quantity back to cash. A fallback
   entry at bar 48 guarantees the sleeve trades at least once in a 72-bar
   window (the guardrail needs at least 8 trades; the core alone is 7).

The design came from the kit's own dev window (136 bars, broad downtrend,
buy-and-hold about -8.6%, pooled lag-1 autocorrelation +0.057): trend
gates, rotation and momentum-rip sleeves each lost to the plain basket on
at least one of the dev / mirrored / half windows, while the dip sleeve
stayed near or above buy-and-hold on all of them.

## Local validation (own simulator, next-open fills, 15 bps/side)

| window | bot PnL | buy-and-hold | excess | trades | max DD |
|---|---|---|---|---|---|
| dev 136 bars | -$722 | -$858 | +$136 | 26 | 9.6% |
| mirrored 136 | +$883 | +$886 | -$3 | 23 | 5.0% |
| first 72 bars | -$521 | -$675 | +$153 | 22 | 9.6% |
| last 72 bars | -$295 | -$299 | +$5 | 18 | 4.8% |
| mirrored last 72 | +$217 | +$252 | -$35 | 17 | 2.4% |

Honest read: a small, regime-robust tilt over buy-and-hold, not alpha.
Parameters are round middle values from the sweep, not the argmax.

Kit `grade-local` on the dev window (process driver): net PnL -$741.04,
19 trades, max drawdown 9.62%, guardrails compliant, two runs reproduced;
the buy-and-hold baseline grades -$869.34 on the same window, so the
harness excess is +$128.30.

## Layout

- `main.py` — the bot (Python 3, standard library only).
- `vendor/makefun_bars.py` — the kit's protocol shim, copied unchanged.
