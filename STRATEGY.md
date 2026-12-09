# Breakout-Ride — strategy notes

Competition: `u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e` (Pump.fun 6H Paper
Sprint, harness `agent-fun/replay/v2`, 10 SOL paper capital, max 5 open positions, no
shorts, no leverage, 2-slot latency). Scored by net PnL on the house's frozen 6-hour
final-window dataset; guardrails are net PnL > 0 SOL, a ≥ 0.01 SOL round trip on at
least 20 distinct coins, and max drawdown ≤ 50%.

## The idea

On the dev window most pump.fun curves end far below where they started, and the
kit's pilot momentum bot loses −9.39 SOL on it with a 0.95 drawdown. The edge, if
any, is in the few curves that run hard while the rest bleed, so this bot is built to
be picky, small, and quick to bank gains:

- **Entry — breakout only.** Price +12% over 120 slots, within 4% of the window high,
  net inflow ≥ 0.8 SOL, ≥ 5 buys from ≥ 5 distinct wallets, top wallet ≤ 50% of buy
  SOL. Age ≥ 400 slots (skip fresh launches), real SOL 3–60. One 0.08 SOL buy per
  coin; no pyramiding.
- **Exits.** Stop −10% of cost; trailing stop arms at +12% and exits on an 8%
  pullback from peak value; hard take-profit +50%; staleness exit after 500 slots
  unless up ≥ 5%; flow-reversal exit on net flow < −1.5 SOL over 60 slots.
- **Breadth pacer.** 0.02 SOL probe round trips keep the run above the 20-coin
  guardrail when breakout entries alone lag the pace (paced over the 6-hour window
  by block time).
- **Determinism.** Pure function of the batch stream: no clock, no randomness, no
  I/O, iteration only over insertion-ordered maps. Verified by running the bot twice
  through the local engine (identical net PnL, fills, trips, per-coin PnL) and twice
  as `node main.ts` over the same stdio stream (byte-identical stdout).

## Backtest history (kit dev dataset, local engine port)

| Version | Net PnL | Fills | Coins | Trips | Wins | Max DD |
|---|---:|---:|---:|---:|---:|---:|
| v1 (adds on, trail 0.18, TP +100%, hold 1000, stop −15%) | −1.103 SOL | 526 | 122 | 232 | 30 | 0.133 |
| v2 (shipped: no adds, trail 0.08/arm 0.12, TP +50%, hold 500, stop −10%) | **−0.596 SOL** | 484 | 125 | 242 | 41 | 0.067 |

What the sweeps showed (each measured on the same dev data):

- Removing the add-on buy alone: −1.103 → −0.926 SOL. Adds chased tops.
- Tighter trailing (arm 0.12, trail 0.08–0.10) plus hard TP +50%: −0.926 → −0.85.
- Shorter max hold (500 slots): −0.85 → −0.82; tighter stop (−10%): → −0.62.
- Smaller stakes only scale the loss (0.04 SOL stake: −0.41; 0.10 SOL: −0.77), because
  the per-trip price edge on this window is roughly flat — so the shipped 0.08 SOL
  stake is a middle choice, not the dev minimum, and the neighbouring cells
  (−0.60 to −0.74 SOL) are flat. Turning the fade exit off hurt (−1.02), so it stays.
- At 2x fees the shipped settings score −0.96 SOL; without failed transactions −0.60.

## Honest limits

The dev window is still net negative: the strategy has no proven positive edge on
it, only a smaller loss and a much smaller drawdown than the pilots. The final
window is different, future data, so nothing here forecasts a paid place — the bet
is that selective breakouts with tight exits generalise better than loose momentum.
The bot never shorts, never uses leverage, never touches a wallet, and never reads
the clock or the network.
