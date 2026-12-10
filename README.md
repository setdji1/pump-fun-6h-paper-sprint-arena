# Pump.fun 6h Paper Sprint — Launch Sniper Bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/setdji1/pump-fun-6h-paper-sprint-arena/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81/setdji1/pump-fun-6h-paper-sprint-arena/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81)

A deterministic paper-trading bot for make.fun's [Pump.fun 6h Paper Sprint: Free Entry Trading Bot Arena](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e919cc81) bounty. It trades 10 SOL of paper money on a live 6-hour pump.fun replay, ranked by net PnL.

## Strategy

Most pump.fun curves die fast, and visible momentum is mostly the top — by the time a curve shows a clean rising tape, the early buyers are already leaving. This bot instead snipes fresh launches: it watches every coin from its CreateEvent and buys only launches that pass a rug filter, within a slot of creation and before any non-creator wallet has bought. Small stakes (0.05 SOL) on many launches, a fast take-profit and an even faster stop, lose little per miss and catch the occasional runner before it rolls over. Tiny probe round trips keep the run above the guardrail bar (a round trip of at least 0.01 SOL on each of at least 20 coins).

- Entry: within 1 slot of creation, before any non-creator wallet has bought, creator buy ≤ 2.5 SOL, creator has not sold, real SOL 0.3–30.
- Size: 0.05 SOL per coin, up to 5 open positions.
- Exits: +5% take profit, −15% stop, 10% trailing stop armed at +10%, 6-slot time limit, exit at once if the creator sells.
- Deterministic: no clock, no randomness, no environment reads — the two graded executions produce byte-identical action logs.

## Run

The grader runs `node main.ts` (Node 22+). `strategy.ts` holds the strategy, `vendor/agentfun-bot.ts` is the kit's SDK shim vendored byte for byte.

## License

MIT — see [LICENSE](LICENSE).
