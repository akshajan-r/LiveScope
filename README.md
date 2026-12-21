# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-21 10:02 UTC._

| | |
|---|---|
| Snapshots collected | **1,935** (7,675,027 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-21 10:01 UTC |
| Hours captured since the first snapshot | 1,914 of 1,921 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-21 10:01 | ok | 2,000 | 1,156 | 30,000 |  |
| 2026-12-21 09:01 | ok | 2,000 | 1,119 | 30,000 |  |
| 2026-12-21 08:01 | ok | 2,000 | 1,190 | 30,000 |  |
| 2026-12-21 07:01 | ok | 2,000 | 1,236 | 30,000 |  |
| 2026-12-21 06:01 | ok | 2,000 | 1,364 | 30,000 |  |
| 2026-12-21 05:01 | ok | 2,000 | 1,483 | 30,000 |  |
| 2026-12-21 04:01 | ok | 2,000 | 1,566 | 30,000 |  |
| 2026-12-21 03:01 | ok | 2,000 | 1,640 | 30,000 |  |
| 2026-12-21 02:01 | ok | 2,000 | 1,707 | 30,000 |  |
| 2026-12-21 01:45 | ok | 2,000 | 1,693 | 30,000 |  |
| 2026-12-21 01:38 | ok | 2,000 | 1,700 | 30,000 |  |
| 2026-12-21 00:01 | ok | 2,000 | 1,817 | 30,000 |  |
| 2026-12-20 23:02 | ok | 2,000 | 1,949 | 30,000 |  |
| 2026-12-20 22:01 | ok | 2,000 | 2,140 | 30,000 |  |
| 2026-12-20 21:01 | ok | 2,000 | 2,237 | 30,000 |  |
| 2026-12-20 20:01 | ok | 2,000 | 2,233 | 30,000 |  |
| 2026-12-20 19:01 | ok | 2,000 | 2,135 | 30,000 |  |
| 2026-12-20 18:05 | ok | 2,000 | 2,048 | 30,000 |  |
| 2026-12-20 18:00 | ok | 2,000 | 2,061 | 30,000 |  |
| 2026-12-20 17:01 | ok | 2,000 | 1,949 | 30,000 |  |
| 2026-12-20 16:01 | ok | 2,000 | 1,853 | 30,000 |  |
| 2026-12-20 15:01 | ok | 2,000 | 1,761 | 30,000 |  |
| 2026-12-20 14:01 | ok | 2,000 | 1,642 | 30,000 |  |
| 2026-12-20 13:01 | ok | 2,000 | 1,522 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
