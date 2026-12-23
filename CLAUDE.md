# CLAUDE.md

## Operating boundary

**This repo's signal logic is frozen.** The S2/S2D/S1 scanner, ranging filter, AO threshold, CSV signalQuality output, scheduler delivery cascade and Pin Scanner rules were validated and pinned in commits `8d3ebd5`..`2edce1b` (anchor tag: `pre-jarvis-universe-2026-04-25`). The radar works. Do not improve, refactor, "clean up" or reorganize any of it: a signal-logic regression, even one that "looks like a fix", costs live trading signal.

Jarvis builds here autonomously under operator supervision. Universe expansion is contained, low-risk and additive; anything else needs a deliberate decision from the operator.

## Scope of authorized changes

Only the **ticker universe**:

- `src/universe.ts`: add new tickers to `TIER2`, expand sector coverage, update `hrHistorical`/`avgRetHistorical`/`maxDdHistorical`/`aoLagHistorical` from new backtest runs.
- Test fixtures and seed-data files, only if they reference the universe directly.
- Documentation (`README.md`, `signals.md`), only when documenting a universe change made in the same PR.

Everything else is off limits without explicit operator approval per change:

- Any signal calculation: `src/scanner.ts` (holds the ranging filter), `src/signals.ts`, `src/signals-s2.ts`, `src/indicators.ts`, and the Pin Scanner rules.
- `src/scheduler.ts` and the delivery cascade code.
- `src/fetch-tickers.ts`, `scripts/fetch.sh`: operator-sanctioned tooling.
- `src/fetcher.ts`, `src/cache.ts`, `src/db.ts`: the data plumbing under the frozen signals.
- Database schema, migrations, OHLC table structure.
- Backtest harness, evaluation pipeline.
- Drive-by refactors of files you happened to read while working on tickers.

If you find a bug in non-universe code, stop and report it (an issue or a message to the operator). Bundling a fix with a ticker addition makes the change unreviewable and risks a silent regression in validated logic.

## Fetching bars

To populate weekly OHLC bars for the universe (e.g. after a universe-expansion PR merges, before the next scheduled scan):

```
./scripts/fetch.sh
```

Do not call `npx tsx src/fetch-tickers.ts` directly. The wrapper sources `/etc/williams-radar.env` for `POLYGON_API_KEY` + `AV_API_KEY`; an agent's environment does not carry them, so the direct call throws `POLYGON_API_KEY environment variable is required`. The symptom is a silent zero-bars result that does not surface until a scan runs against an empty cache. If `fetch.sh` fails, stop and report; do not edit pipeline code or invoke the TS entry point to get around it.

Polygon is the primary weekly source since 2026-07-14 (13s inter-call throttle, free 5 req/min; full-universe fetch ≈ 85 min). AV is a scarce fallback (free tier: 25 req/day). The wrapper exits non-zero on any ticker error.

## Backfill and backtest data

- **`scripts/backfill-polygon.ts`** (operator-sanctioned, 2026-08-16) replaces the Alpha-Vantage-era bars (< 2024-07-19, dividend-adjusted closes) with Polygon split-adjusted bars, so the history shares one basis. It is a dry run by default; run it under the env file exactly as its header shows (`systemd-run -p EnvironmentFile=/etc/williams-radar.env … npx tsx scripts/backfill-polygon.ts [--apply]`), never with the key pasted.
  - `--apply` backs radar.db up first and verifies that live-era rows and each ticker's `MAX(fetched_at)` are unchanged, so Friday's fetch still triggers. It refuses on Fridays 15:00–20:00 MX (scan window) and refuses to overwrite an existing backup.
  - Exit 4 means nothing was written: the key's plan cannot serve history before the seam (free tier = 2 y, the case as of 2026-08-16).
  - Only bars inside `--lookback-years` (≤ 9, the frozen fetcher's 500-bar cap) are converted. Older bars keep the AV basis, so the basis boundary moves to about the lookback start.
- **`scripts/tfm/fetch-reference.ts` + `scripts/tfm/make-splitbasis-db.py`** build a backtest copy of radar.db on Polygon's split-only basis; they open production radar.db read-only. Data facts to know: AV-era rows carry an adjusted close but raw open/high/low; the AV↔Polygon basis seam is 2024-07-19; spin-off distributions are not in the dividend feed, so ~15% of AV rows (35 tickers inside 2017+) stay unreconcilable and are excluded via `clean_from`.
- **TimesFM was discarded from the Radar on 2026-08-16** (gate FAIL ×3 and no improvement over a σ52 band; `docs/timesfm-fase1-spec.md` §10). `scripts/tfm/` stays only as the archived backtest harness: every script opens radar.db read-only, and no unit or timer exists.
- **`scripts/sigma52-band.ts --week <ISO-week>`** prints the 4-week 80% price band (52-week σ random walk) for the week's S1/S2D/S2 signals. Read-only, stdout only; it is an annotation, not a signal.

## PR shape

- One PR per ticker batch, branched off the latest `origin/main` (or stacked on an open universe-expansion PR).
- Title: `feat(universe): <what was added>`, not `refactor` or `fix`, for ticker work.
- Body: the new tickers, their source/justification (backtest rank, sector coverage gap, etc.), and confirmation that no other files changed.
- The diff is confined to `src/universe.ts` + universe-related fixtures + universe-related doc lines. If it touches anything else, split it.

## Recovery anchor

Tag `pre-jarvis-universe-2026-04-25` on commit `2edce1b` is the last validated state before universe expansion began. If the signal logic ever drifts, `git reset --hard pre-jarvis-universe-2026-04-25` recovers it. That is the operator's call, not an agent's: it discards uncommitted work and also every later commit, including the coverage guard and the `sort=desc` fix below. To see the drift first, diff the signal files against the tag.

## Operations pins (2026-09-12, after the W37 re-issue)

- **Universe = 366** (`src/universe.test.ts` asserts no duplicate entries; 20 dead tickers retired 2026-09-12). Never re-add PARA: it now resolves to Banzai International on Polygon. APGE was retired 2026-09-26 (delisted 2026-09-04).
- **`src/fetch-polygon.ts` requests `sort=desc`.** Never revert to `asc`: the free tier truncates ascending responses at 104 rows, and the row dropped is the newest bar. Evidence: `results/probes/2026-09-12-polygon-sort-cap.md`.
- **Bar-coverage guard** (`src/coverage.ts`, `ensureBarCoverage()` in `src/scheduler.ts`): the weekly run refuses to scan last week's bars. Below `RADAR_COVERAGE_MIN` (0.9) it waits/refetches lagging tickers twice, then sends a Telegram alert and aborts before scan/push/publish. On a pass, lagging tickers are excluded from the scan. Look for the `[coverage]` line in `journalctl -u williams-radar` every Friday.
- **Re-issue a week** (provider published late): Saturday, `set -a; . /etc/williams-radar.env; set +a; npx tsx src/scheduler.ts --run-now --refetch` from this directory, detached (`setsid nohup … &`). It re-pushes the CSV + `signals.md`, re-sends Telegram and regenerates the Journal page, which loses the analyst prose: republish that with `scripts/publish-journal.mjs` in the CMS repository.
- `src/radar.ts` is a legacy CLI without the coverage guard; do not use it for production weeks.
- **Journal scorecard rows** without this week's bar, or whose ticker left the universe, print `— | — | —` "not measured" and are excluded from the summary. Leave them.
- **Retrospective**: `docs/LEARNINGS-2026-09-12-W37-REISSUE.md` (pipeline P1–P7 + analyst J1–J10, fact-checked).
