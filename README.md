# Token Radar

[![make.fun bounty](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun rank](https://make.fun/badge/token-radar-01/erky027-cpu/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun reward](https://make.fun/badge/token-radar-01/erky027-cpu/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

A pre-token launch radar: 226 protocols from the DefiLlama snapshot of 2026-11-14,
ranked by implied value, each with a concrete farm plan. Built for the
[make.fun bounty "Build the best token launch radar"](https://make.fun/bounty/token-radar-01).

## What it is

The watchlist is the floor: every protocol with at least $50M of TVL and no token
on record (40 protocols). The early radar adds every rankable pre-token protocol
below that floor (186 more). Above the floor only the watchlist belongs on the
board — the giant wrapped and staked products up there are derivatives of tokens
that already trade, so they are scored down, not ranked at the top. The 40
protocols that already have a live token are set aside with their market caps
shown, not mixed into the ranking.

## The model (radar-2)

One function scores every protocol from the snapshot figures alone:

```
implied = round( tvl_usd x 0.25
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1825) / 1825 x 0.4)
  x (1 + min(chains - 1, 5) x 0.03)
  x candidate )
```

- **Size:** TVL x 0.25 — the prize is a quarter of the value already locked in.
- **Growth:** seven-day TVL change, clamped to -60%..+120%, at half weight.
- **Maturity:** age with no token, over five years — the longer it has run
  tokenless, the nearer the launch. An unlisted age uses 365 days.
- **Breadth:** +3% per extra chain, up to five.
- **Candidate:** x0.6 for a bridged or staked product, whose launch would be a
  derivative of a token that already trades.

No protocol name is special-cased and no row is hand-picked.

## Farm plans

Every row carries an 8-step farm plan derived from its own category, chains,
TVL and age: the action to take, the capital tier ($50 / $100 / $150 / $250 by
TVL), the hold (30 / 45 / 60 days by age), and a cost and time for every step.
The dashboard renders the same plan from the same derivation, so the page and
`board.json` agree.

## Run it

Node 22, standard library only. No install step.

```sh
node main.ts --input /path/to/snapshot.json
```

Reads `/input/snapshot.json` (or `--input <path>`), writes `board.json`,
`data.js`, `dashboard/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR`), and writes `dossier.json` last. Two runs write
identical bytes.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the board and the dossier.
- `lib/model.ts` — the radar-2 model, the farm-plan derivation, the board writer.
- `vendor/makefun-board.ts` — make.fun's dashboard-dossier library, unchanged.
- `dashboard/` — the board itself: `index.html`, `app.css`, `app.js`. No network.
- `screenshots/` — board, detail view, filtered view (1440x900).

## License

MIT. See `LICENSE`.
