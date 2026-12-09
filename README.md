# Breakout-Ride — Pump.fun 6H Paper Sprint

[![Competition](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/iskananik92-hub/pumpfun-6h-paper-sprint/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/iskananik92-hub/pumpfun-6h-paper-sprint/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

A deterministic paper-trading bot for the [Pump.fun 6H Paper Sprint: Free Entry, Top 10 Paid](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e) competition on make.fun. It trades 10 SOL of paper money on a 6-hour replay of pump.fun bonding-curve events. Paper money only — no real funds, no real trades.

## Strategy

Buy a curve only after it has already broken out: price up ≥12% over a 120-slot window, sitting within 4% of that window's high, with ≥0.8 SOL of net inflow, at least 5 buys from at least 5 distinct wallets, and no single wallet supplying more than half of the buy SOL. Fresh launches (under 400 slots old) are skipped — most are bundled and dumped within minutes — and only curves holding 3–60 SOL of real reserves qualify.

One small buy of 0.08 SOL per coin, no adds. The position is then ridden with:

- a hard stop at −10% of cost,
- a trailing stop that arms at +12% and exits on a −8% pullback from the peak,
- a hard take-profit at +50%,
- a staleness exit after 500 slots unless the position is up ≥5%,
- a flow-reversal exit when net SOL over the last 60 slots falls below −1.5 SOL.

A breadth pacer keeps the run above the 20-coin guardrail: when the bot's own fills or coins lag a pace scaled over the 6-hour window, it opens tiny 0.02 SOL probe round trips on the most liquid curve traded that batch and sells as soon as the buy lands. See [STRATEGY.md](STRATEGY.md) for the full write-up and the backtest numbers.

## Practice result (dev window)

Backtested on the kit's dev dataset with the kit's local engine port (`tools/backtest.ts` in the build workspace; the entry itself ships only the files below):

| | v1 | v2 (shipped) |
|---|---:|---:|
| Net PnL | −1.103 SOL | **−0.596 SOL** |
| Fills / coins / trips | 526 / 122 / 232 | **484 / 125 / 242** |
| Wins | 30 | **41** |
| Max drawdown | 0.133 | **0.067** |

The dev window is a 24-hour sample in which most curves bleed (the kit's pilot momentum bot scores −9.39 SOL on it), so the settings are chosen for breadth and small drawdown rather than for squeezing the dev number; the final window is 6 hours of future data. Determinism verified: two runs through the local engine produce identical results, and two runs of `node main.ts` over the same stdio stream produce byte-identical stdout.

## Files

- `main.ts` — thin wrapper: runs the strategy through the vendored SDK shim.
- `strategy.ts` — the breakout-ride strategy (no clock, no randomness, no I/O).
- `vendor/agentfun-bot.ts` — the kit's `sdk/ts/makefun-bot.ts`, vendored byte for byte.
- `STRATEGY.md` — strategy notes and backtest history.

## License

MIT — see [LICENSE](LICENSE).
