# cbBTC Dip-Ladder Bot — btc-race-24h-20261130-0200

[![Competition](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![Rank](https://make.fun/badge/btc-race-24h-20261130-0200/diboyy/btc-race-24h-20261130-0200-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![Reward](https://make.fun/badge/btc-race-24h-20261130-0200/diboyy/btc-race-24h-20261130-0200-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

A from-scratch cbBTC paper-trading bot for the [btc-race-24h-20261130-0200 bounty](https://make.fun/bounty/btc-race-24h-20261130-0200): $100 prize pool, top 50, free entry. It trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, starting from 1,000 USDC of paper money.

## Strategy

The dev window is range-bound (BTC +0.15% over 24h) with one big drop-then-rally swing, so the bot buys dips against a mean and sells the recovery in stages — two sleeves on one long-only position:

- **Anchor:** the close 40+ bps below its 120-bar SMA buys a 250 USDC rung (up to 4 rungs); it sells a quarter at each recovery rung (+20/+40/+60/+90 bps above the SMA, only while in profit), with a 120 bps stop and a 480-bar hold cap.
- **Scalp:** the close 4+ bps below its 10-bar SMA buys a 100 USDC rung (up to 4); it sells a third at each recovery rung (+5/+10/+15 bps), or everything on +15 bps profit, a 100 bps stop, or 60 bars held. An anchor dip while a scalp position is open upgrades the whole position to the anchor sleeve.

Guards: partial sells under 100 USDC become sell-alls (the engine rejects smaller partials); exit stages advance only on filled sells; no new buys after bar 1380; 30-bar pause after a full sell. All arithmetic is integer, no wall clock, no network, no randomness — deterministic.

## Dev grade

Measured with the exact-fill-model backtester (`replay.py`) on the kit's frozen dev window: **net PnL +$11.46, 40 trades, fees $2.24, max drawdown 0.85%, 0 rejections**; position flat at the end. The profit is one anchor swing trade (+$13.39: four rungs bought into the drop, sold across the rally) minus ~$1.93 of roughly breakeven scalp trips. The parameter plateau is broad (anchor SMA 300–360, dip 75–90 bps all profit $11–$15), so the chosen point is mid-plateau, not a peak.

## Layout

- `main.py` — the entry program
- `vendor/makefun_bars.py` — the kit's bars-replay SDK shim, unchanged

## License

MIT — see `LICENSE`.
