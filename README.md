# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/595cc/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/595cc/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for make.fun's "Build the best token launch radar" bounty ($1,325 in USDC).
It ranks the pre-token protocols in a sealed DefiLlama snapshot (2026-11-14, 758 protocols,
40 on the watchlist) by an implied token value, and gives every ranked protocol a farm plan.

## The model (radar-2)

Implied value is fitted, not asserted. An ordinary-least-squares fit of
`log10(market cap)` on `log10(TVL)` over the snapshot's own 119 tokenized, non-exchange
protocols gives the size elasticity (slope about 0.45: ten times the TVL is worth about
three times as much, because market-cap/TVL falls as TVL rises) plus per-category offsets,
shrunk by half because each category has only 6-15 tokenized peers. Growth (7-day TVL
change, clamped, weight 0.5) and maturity (age since first listing, 0.6-1.0) are stated
priors, not fitted terms: the snapshot holds a single down week, and fitting growth on it
would pay protocols for shrinking.

Held-out check (peers split in two by slug order, model fitted on one half and scored on
the other, then swapped): the fitted model errs by 0.531 dex (median absolute log10
error) against the tokenized peers' real market caps, versus 0.719 dex for a flat
0.25 x TVL starter. Full numbers are in the dashboard's methodology panel, computed at
run time from the snapshot.

Wrapped, staked and bridged products are set aside (the watchlist's own exclusion rule,
applied to the early rows too): WBTC is Bitcoin on Ethereum, not a protocol awaiting its
own launch. Live-token protocols are set aside with their market caps shown as facts.
The board holds 198 rows: all 40 watchlist protocols plus every other rankable pre-token
protocol in the snapshot.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

`main.ts` (Node 22, standard library only, deterministic) reads the sealed snapshot,
writes `board.json`, `data.js`, copies `dashboard/` and `screenshots/` to the output
directory, and writes `dossier.json`. Open `out/dashboard/index.html` in a browser:
the board is sortable, filterable and searchable, every row opens a detail view with
its model breakdown and farm plan, and a Live token tab shows the protocols that
already trade. The Export CSV button downloads the board exactly as shown —
same rows, same order, same filters — as a CSV file built in the browser, so
the ranking can go straight into a spreadsheet. The Live token tab exports
that tab instead, with market caps rather than implied values.

## Layout

- `main.ts` — entrypoint: snapshot in, board + dashboard + dossier out
- `lib/model.ts` — the fitted value model, the board builder and the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored)
- `dashboard/` — the static dashboard (index.html, app.css, app.js; no network)
- `screenshots/` — board, detail and filtered views of the dashboard

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
