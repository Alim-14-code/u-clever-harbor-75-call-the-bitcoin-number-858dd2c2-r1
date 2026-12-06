# Call the Bitcoin number — R1

[![make.fun · u-clever-harbor-75-call-the-bitcoin-number-858dd2c2](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)
[![rank](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/Alim-14-code/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2-r1/rank.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)
[![reward](https://make.fun/badge/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2/Alim-14-code/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2-r1/reward.svg)](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-call-the-bitcoin-number-858dd2c2)

One Bitcoin price call for **00:00 UTC on 8 December 2026**: a definite number
plus one sentence of reasoning, written by `main.py` to `/output/entry.txt`.

## The call

> Bitcoin trades at $43,950 at 00:00 UTC on 8 December 2026, because spot
> bids held the $42,275 flush low twice and short covering lifts price back
> toward the failed $44,600 high, while thin weekend liquidity caps the
> bounce below it.

## Why this number

- **Live price at build** (6 Dec 2026 ~07:50 WIB, CoinGecko): BTC **$43,261**.
- **The flush low**: $42,275 — tested and held on spot bids.
- **The failed high**: $44,600 — the rebound that could not stick.
- **The move**: $43,261 → $43,950 is +1.6% — a capped bounce back toward the
  failed high, not a breakout claim. The driver (held low → short covering)
  supports exactly that size and direction.

## Run

```sh
python3 main.py   # writes /output/entry.txt (232 chars)
```

Built for the [make.fun bounty](https://make.fun/bounty/u-clever-harbor-75-call-the-bitcoin-number-858dd2c2).
