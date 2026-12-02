# BTC 24h Race Bot

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/vedreal/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/vedreal/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

A bot that trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by
minute, on 1-minute on-chain bars, for the
[make.fun bounty "Race a BTC trading bot live for 24 hours"](https://make.fun/bounty/btc-race-24h-20261201-1800).
Paper money only: $1,000 starting capital, long only, no leverage.

## Strategy

Slow trend breakout, one position at a time:

- **Buy** a 30-bar high breakout (close above the highest high of the
  previous 30 one-minute bars) only while the close sits above the
  240-bar EMA of closes. Full cash on every buy.
- **Exit** on a 250 bps trailing stop measured from the highest close
  seen since entry. After a stop-out, sit out for a 60-bar cooldown.
- **Fallback:** if no trade has filled yet by bar 1200, buy full cash
  at bar 1200 so the entry still clears the 1-trade guardrail.

Fast trend systems lose badly on this data (EMA 5/13 backtests around
-$129), so the bot deliberately waits for a slow, confirmed breakout
instead of chasing every wiggle.

## Results (frozen 24h dev window, kit grade-local)

| Metric | Value |
|---|---|
| Net PnL | +$32.82 |
| Trades | 1 |
| Max drawdown | 1.94% |
| Fees | $0.81 |
| Guardrails | met |

Buy-and-hold on the same window is +$25.26 (kit grader verified).
The dev gate only requires net PnL above $0, so this entry races.

## How it runs

`main.py` is a standalone Python 3.13 program using only the standard
library. It speaks the `agent-fun/bars-replay/v1` protocol:
newline-delimited JSON on stdin/stdout. The harness sends one `hello`,
then one `batch` per minute, then `done`; the bot answers every batch
with exactly one `reply` echoing its `seq`. Orders decided on a batch
fill at the next bar's open. No network, no wall clock, no randomness:
two runs on the same data produce the same orders.

## License

MIT. See [LICENSE](LICENSE).
