# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-22 12:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,961** (7,772,058 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-22 12:02 UTC |
| Hours captured since the first snapshot | 1,940 of 1,947 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-22 12:02 | ok | 2,000 | 1,353 | 30,000 |  |
| 2026-12-22 11:01 | ok | 2,000 | 1,311 | 30,000 |  |
| 2026-12-22 10:01 | ok | 2,000 | 1,226 | 30,000 |  |
| 2026-12-22 09:01 | ok | 2,000 | 1,211 | 30,000 |  |
| 2026-12-22 08:01 | ok | 2,000 | 1,244 | 30,000 |  |
| 2026-12-22 07:01 | ok | 2,000 | 1,356 | 30,000 |  |
| 2026-12-22 06:01 | ok | 2,000 | 1,482 | 30,000 |  |
| 2026-12-22 05:02 | ok | 2,000 | 1,622 | 30,000 |  |
| 2026-12-22 04:01 | ok | 2,000 | 1,721 | 30,000 |  |
| 2026-12-22 03:01 | ok | 2,000 | 1,827 | 30,000 |  |
| 2026-12-22 02:01 | ok | 2,000 | 1,882 | 30,000 |  |
| 2026-12-22 01:01 | ok | 2,000 | 1,908 | 30,000 |  |
| 2026-12-22 00:01 | ok | 2,000 | 1,990 | 30,000 |  |
| 2026-12-21 23:01 | ok | 2,000 | 2,168 | 30,000 |  |
| 2026-12-21 22:01 | ok | 2,000 | 2,307 | 30,000 |  |
| 2026-12-21 21:02 | ok | 2,000 | 2,416 | 30,000 |  |
| 2026-12-21 20:01 | ok | 2,000 | 2,395 | 30,000 |  |
| 2026-12-21 19:01 | ok | 2,000 | 2,326 | 30,000 |  |
| 2026-12-21 18:01 | ok | 2,000 | 2,142 | 30,000 |  |
| 2026-12-21 17:01 | ok | 2,000 | 2,010 | 30,000 |  |
| 2026-12-21 16:01 | ok | 2,000 | 1,869 | 30,000 |  |
| 2026-12-21 15:01 | ok | 2,000 | 1,747 | 30,000 |  |
| 2026-12-21 14:01 | ok | 2,000 | 1,570 | 30,000 |  |
| 2026-12-21 13:01 | ok | 2,000 | 1,435 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
