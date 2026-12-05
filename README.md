# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-05 01:01 UTC._

| | |
|---|---|
| Snapshots collected | **1,536** (6,118,098 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-05 01:01 UTC |
| Hours captured since the first snapshot | 1,521 of 1,528 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-05 01:01 | ok | 2,000 | 2,348 | 30,000 |  |
| 2026-12-05 00:01 | ok | 2,000 | 2,391 | 30,000 |  |
| 2026-12-04 23:01 | ok | 2,000 | 2,462 | 30,000 |  |
| 2026-12-04 22:01 | ok | 2,000 | 2,564 | 30,000 |  |
| 2026-12-04 21:01 | ok | 2,000 | 2,704 | 30,000 |  |
| 2026-12-04 20:01 | ok | 2,000 | 2,677 | 30,000 |  |
| 2026-12-04 19:01 | ok | 2,000 | 2,606 | 30,000 |  |
| 2026-12-04 18:01 | ok | 2,000 | 2,479 | 30,000 |  |
| 2026-12-04 17:01 | ok | 2,000 | 2,332 | 30,000 |  |
| 2026-12-04 16:01 | ok | 2,000 | 2,176 | 30,000 |  |
| 2026-12-04 15:01 | ok | 2,000 | 2,071 | 30,000 |  |
| 2026-12-04 14:01 | ok | 2,000 | 1,938 | 30,000 |  |
| 2026-12-04 13:01 | ok | 2,000 | 1,783 | 30,000 |  |
| 2026-12-04 12:02 | ok | 2,000 | 1,643 | 30,000 |  |
| 2026-12-04 11:01 | ok | 2,000 | 1,555 | 30,000 |  |
| 2026-12-04 10:01 | ok | 2,000 | 1,441 | 30,000 |  |
| 2026-12-04 09:01 | ok | 2,000 | 1,372 | 30,000 |  |
| 2026-12-04 08:01 | ok | 2,000 | 1,416 | 30,000 |  |
| 2026-12-04 07:01 | ok | 2,000 | 1,464 | 30,000 |  |
| 2026-12-04 06:01 | ok | 2,000 | 1,621 | 30,000 |  |
| 2026-12-04 05:01 | ok | 2,000 | 1,815 | 30,000 |  |
| 2026-12-04 04:01 | ok | 2,000 | 1,927 | 30,000 |  |
| 2026-12-04 03:01 | ok | 2,000 | 1,968 | 30,000 |  |
| 2026-12-04 02:01 | ok | 2,000 | 2,067 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
