# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/alvian24kei/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/alvian24kei/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for make.fun competition `token-radar-01` ($1,325, ten paid places). One program
reads a sealed snapshot of 758 DefiLlama protocols and writes a ranked board of the pre-token protocols
worth farming next, with a concrete farm plan for each — plus a static dashboard that shows the board,
the model behind it, and a sandbox to test what the ranking depends on.

## The model (radar-2)

Implied value is fitted from the snapshot's own figures, never from a hand-kept list of names:

```
implied = round(tvl_usd x peer_multiple x growth_mult x maturity_mult x launch_odds)
```

- **Peer multiple (fitted): 0.246x** — the median market-cap-to-TVL ratio of the 120 live-token
  protocols in this snapshot. The dashboard reports a held-out check: the multiple fitted on one half
  of the live-token peers predicts the other half's market caps with a median absolute error of 86.7%.
  Valuations are noisy; every implied value is an order of magnitude, not a price.
- **Growth multiplier:** `1 + clamp(change_7d, -60, 120) / 100 x 0.5`.
- **Maturity multiplier:** `0.6 + min(age_days, 1095) / 1095 x 0.4` — age is the time since the protocol
  was first listed; an unlisted age uses 365 days.
- **Launch odds:** the share of same-age protocols that record a token (0–6 months 27%, 6–12 months
  42%, 1–2 years 40%, 2–3 years 58%, 3+ years 85%; unknown age 82%).

The board ranks only genuine pre-token protocols: the watchlist's own exclusion rule (no wrapped,
staked or bridged product, no exchange, no versioned pool) applied to every row. All 40 watchlist
protocols are covered, plus 158 more genuine pre-token protocols — 198 rows. 144 pre-token products
were left out as wrapped, staked or bridged: they record a token that already trades, not a launch of
their own. Live-token protocols are set aside with their market caps shown.

## Farm plans

Every row carries a 7-step plan derived from the protocol's own record (category, chains, TVL, age):
the action, the capital, the gas (Ethereum mainnet costs an order of magnitude more than the other
chains — a labelled estimate), a weekly qualifying action, a hold window, a points check, a safe claim
step, and a farm log. The detail view also states the all-in cost for 8 weeks.

## How to run

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input ../token-radar-01-kit/input/snapshot.json
```

Writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`.
Deterministic: no clock, no randomness — two runs write identical bytes.

## Licence

MIT — see `LICENSE`.
