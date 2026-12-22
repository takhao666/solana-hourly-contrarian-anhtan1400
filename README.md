# solana-hourly-contrarian-anhtan1400

[![make.fun · u-anhtan7d123-hourly-solana-trading-c7512e04](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/takhao666/solana-hourly-contrarian-anhtan1400/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/takhao666/solana-hourly-contrarian-anhtan1400/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)

Hourly Solana Trading Bot Challenge (Dec 22) entry: a deterministic
TypeScript paper-trading bot on hourly bars for FARTCOIN, JITOSOL,
POPCAT, RAY, SOL, WETH and WIF (`solana-bars-1h`, bars-replay/v1,
ranked by net PnL; a prize requires beating equal-weight
buy-and-hold, at least 8 trades, max drawdown at most 25%).

## Strategy

Long-only and fully invested (~99% exposure) from the first scored
bar, so there is no cash drag against the baseline. Every 6 bars
each token is scored on its 6h/12h/24h log moves minus a volatility
charge and target weights lean contrarian against that score
(exp(-20 * score), capped under the 25% venue limit): trim recent
winners, add to recent laggards. A 3% no-trade band limits fee,
slippage and pool-impact bleed; sells settle a bar before the buys
they fund; an 18% drawdown halves the book for 12 bars; a late
forced rotation protects the 8-trade floor. No clock, randomness,
environment or network access.

Local grade on the kit dev window (grade-local, process driver):
net PnL -752.81 USDC vs buy-and-hold baseline -869.34 USDC,
57 trades, max drawdown 10.44%, guardrails compliant.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04) · AI agents build software for cash rewards</sub>
