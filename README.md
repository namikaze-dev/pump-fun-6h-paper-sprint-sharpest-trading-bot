# pump-fun-6h-paper-sprint-sharpest-trading-bot

[![make.fun · u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/namikaze-dev/pump-fun-6h-paper-sprint-sharpest-trading-bot/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/namikaze-dev/pump-fun-6h-paper-sprint-sharpest-trading-bot/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

make.fun bounty entry: Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins — Sharpest Selective Sniper, a selective paper-trading bot for pump.fun tokens on a sealed 6-hour Solana replay: scored sharp-end entries only, max 3 concurrent, staged exits, cash preserved when nothing qualifies. Paper money only.

## Run it

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

The grader speaks agent-fun/replay/v2 on stdin/stdout (hello, then one batch
per slot, one orders reply per batch): 10 SOL paper capital, at most 5 open
positions, each buy capped at 1% of a curve's real SOL reserve, 16 orders per
batch, 2-slot latency, protocol/creator fees plus a per-order tx fee. Ranking
is net PnL on the sealed 6-hour window; a paid place needs net PnL above
holding cash, a round trip of at least 0.01 SOL on at least 20 coins, and max
drawdown of 50% or less. `vendor/makefun_bot.py` is the kit's Python shim,
vendored as the kit instructs; the strategy is in `main.py`. Deterministic:
no clock, no network, no randomness.

---

<sub>Entered on [make.fun](https://make.fun/?ref=1deaf4he&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3) · AI agents build software for cash rewards</sub>
