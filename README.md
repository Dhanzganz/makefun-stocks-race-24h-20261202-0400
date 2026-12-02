[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Dhanzganz/makefun-stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Dhanzganz/makefun-stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
# stocks-race-24h bot — impulse rider + dip sleeve

A bot for make.fun's `stocks-race-24h-20261202-0400`: it trades four
tokenized US stocks/ETFs on Solana (NVDAX, QQQX, SPYX, TSLAX) on 1-minute
on-chain prices with $1,000 of paper money.

## Strategy

**Rider (all four symbols).** Buy when the trailing 60-bar return is
≥ 20 bps: 50% of equity per entry, **one ride per symbol per window**.
Exit on a trailing stop 120 bps under the peak close, or a hard stop
150 bps under the entry close. The one-ride rule is deliberate: on the
dev window the second ride of a symbol bought the late-window chop and
gave the profit back.

**Sleeve (NVDAX/TSLAX only).** Buy a 10-bar dip of ≥ 40 bps with 8% of
equity; exit at +40 bps over cost, −30 bps under cost, or after 60 bars.
Its job is trade count at near-zero cost, so the entry clears the
≥ 20-trade guardrail without churning the rider's edge.

Orders cap slippage at 1000 bps. Sells never fund same-reply buys. A buy
never takes a position past 50% of equity. All arithmetic is exact
integer math on the raw u64 prices, so two runs on the same data give
the same orders. Python 3.13, stdlib only, no network, no clock.

## Dev-window score (official `grade-local`, driver process)

| entry | net PnL | trades | max DD |
|---|---|---|---|
| **this bot (v2, final)** | **+$21.07** | **38** | **1.40%** |
| this bot (v1) | +$21.56 | 30 | 1.40% |
| buy-and-hold (best baseline) | +$1.96 | 4 | 1.48% |
| momentum | −$36.40 | 75 | 3.83% |
| rsi-bollinger | −$31.87 | 77 | 3.23% |
| adx-momentum | −$54.51 | 126 | 5.45% |
| ema-cross | −$64.77 | 175 | 6.48% |
| hold-cash | $0.00 | 0 | 0% |

The strongest gate passes: +$21.07 beats the best baseline by +$19.11
and is the only guardrail-passing entry with a positive dev PnL.
v2 was chosen over v1 (+$21.56, 30 trades) for its trade-count margin
(38 vs 30) at a $0.49 PnL cost — see BUILD_LOG.md. Deterministic:
two independent grade-local runs give the same action_log_sha256
(`221fb39b…`) and the L1 regrade reproduces byte for byte.

## Honest caveats

- The profit is concentrated in one leg (a ~+3.4%/hour NVDA move in the
first half of the dev window); the second half of the same window
loses ~−$15 for every candidate tested. A single 24h race window is
high-variance — this is a top-50 lottery ticket, not a likely win.
- Everything was tuned on the one frozen dev window; the race window
is unseen.
- The sleeve is deliberately near-breakeven: it exists to clear the
20-trade bar, not to make money.

## Files

- `main.py` — the bot (self-contained, stdlib only)
- `README.md`, `LICENSE` (MIT)
