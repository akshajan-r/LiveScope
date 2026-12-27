# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-27 10:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,080** (8,189,316 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-27 10:01 UTC |
| Hours captured since the first snapshot | 2,058 of 2,065 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-27 10:01 | ok | 2,000 | 1,182 | 30,000 |  |
| 2026-12-27 09:01 | ok | 2,000 | 1,144 | 30,000 |  |
| 2026-12-27 08:01 | ok | 2,000 | 1,175 | 30,000 |  |
| 2026-12-27 07:01 | ok | 2,000 | 1,273 | 30,000 |  |
| 2026-12-27 06:01 | ok | 2,000 | 1,382 | 30,000 |  |
| 2026-12-27 05:01 | ok | 2,000 | 1,459 | 30,000 |  |
| 2026-12-27 04:01 | ok | 2,000 | 1,511 | 30,000 |  |
| 2026-12-27 03:01 | ok | 2,000 | 1,527 | 30,000 |  |
| 2026-12-27 02:02 | ok | 2,000 | 1,575 | 30,000 |  |
| 2026-12-27 01:01 | ok | 2,000 | 1,619 | 30,000 |  |
| 2026-12-27 00:01 | ok | 2,000 | 1,600 | 30,000 |  |
| 2026-12-26 23:01 | ok | 2,000 | 1,659 | 30,000 |  |
| 2026-12-26 22:01 | ok | 2,000 | 1,802 | 30,000 |  |
| 2026-12-26 21:01 | ok | 2,000 | 1,899 | 30,000 |  |
| 2026-12-26 20:01 | ok | 2,000 | 1,883 | 30,000 |  |
| 2026-12-26 19:02 | ok | 2,000 | 1,797 | 30,000 |  |
| 2026-12-26 18:02 | ok | 2,000 | 1,726 | 30,000 |  |
| 2026-12-26 17:01 | ok | 2,000 | 1,693 | 30,000 |  |
| 2026-12-26 16:01 | ok | 2,000 | 1,558 | 30,000 |  |
| 2026-12-26 15:01 | ok | 2,000 | 1,410 | 30,000 |  |
| 2026-12-26 14:01 | ok | 2,000 | 1,304 | 30,000 |  |
| 2026-12-26 13:01 | ok | 2,000 | 1,203 | 30,000 |  |
| 2026-12-26 12:02 | ok | 2,000 | 1,093 | 30,000 |  |
| 2026-12-26 11:01 | ok | 2,000 | 1,045 | 30,000 |  |

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
