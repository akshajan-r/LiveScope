# LiveScope data branch

Written by the `Collect and publish` workflow; do not edit by hand.

## Collection status

_Updated 2026-12-28 01:02 UTC._

| | |
|---|---|
| Snapshots collected | **2,094** (8,241,931 rows) |
| First / latest | 2026-10-02 10:42 / 2026-12-28 01:01 UTC |
| Hours captured since the first snapshot | 2,072 of 2,080 (100%) |
| Creators in the tracking panel | 30,000 |
| Failed runs | 0 |

### Last 24 runs

| Time (UTC) | Status | Top-list rows | Panel rows | Panel size | Notes |
|---|---|---|---|---|---|
| 2026-12-28 01:01 | ok | 2,000 | 1,699 | 30,000 |  |
| 2026-12-28 00:01 | ok | 2,000 | 1,715 | 30,000 |  |
| 2026-12-27 23:01 | ok | 2,000 | 1,856 | 30,000 |  |
| 2026-12-27 22:01 | ok | 2,000 | 2,036 | 30,000 |  |
| 2026-12-27 21:01 | ok | 2,000 | 2,076 | 30,000 |  |
| 2026-12-27 20:01 | ok | 2,000 | 2,072 | 30,000 |  |
| 2026-12-27 19:01 | ok | 2,000 | 1,963 | 30,000 |  |
| 2026-12-27 18:01 | ok | 2,000 | 1,921 | 30,000 |  |
| 2026-12-27 17:01 | ok | 2,000 | 1,810 | 30,000 |  |
| 2026-12-27 16:01 | ok | 2,000 | 1,700 | 30,000 |  |
| 2026-12-27 15:01 | ok | 2,000 | 1,640 | 30,000 |  |
| 2026-12-27 14:01 | ok | 2,000 | 1,512 | 30,000 |  |
| 2026-12-27 13:01 | ok | 2,000 | 1,376 | 30,000 |  |
| 2026-12-27 12:01 | ok | 2,000 | 1,239 | 30,000 |  |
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

## Layout

- `raw/twitch_streams/date=YYYY-MM-DD/HHMM.parquet`: one file per hourly snapshot
- `state/panel.parquet`: the creators tracked outside the top list
- `manifest/runs.jsonl`: one line per run, with row counts and data-quality results
