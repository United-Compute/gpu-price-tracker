# Changelog

Format changes to the dataset and the API. Adding a column is not breaking; renaming or removing
one bumps `schema_version` (in `data/schema.json` and `offers.json`).

## Per-GPU daily JSON history (8 Dec 2026)

Not breaking (new files only). `data/history/json/{gpu_id}/{YYYY-MM-DD}.json.gz`: one gzipped JSON
file per GPU and finished UTC day, backfilled to 19 Nov 2026, with each offer's state at 00:00 UTC
(`open`), every change that day (`changes`), per-offer and per-cloud daily min / max /
time-weighted avg and share of the day in stock (`daily`, `clouds`), and `availability`.
`data/history/json/manifest.json` lists the GPUs and dates. Files never change once written.
They back the API endpoint [`/api/v1/history`](https://unitedcompute.ai/api#history).

## Schema version 2 (28 Nov 2026)

New: whole multi-GPU machines (2, 4 or 8 GPUs rented together, e.g. an 8x H100 node), collected
since 28 Nov 2026 for about 50 clouds. Prices stay per GPU-hour; a machine costs
`price_per_hour * gpu_count`.

- `gpu_count` is now also a column in `price_changes` (history files) and `daily_prices`
  (it was always 1 in `offers` before).
- Machine rows have `offer_id` ending in `|<n>x` (e.g. `lambda|gpu_8x_h100_sxm5|default|on_demand|8x`);
  single-GPU ids are unchanged.
- To keep the old single-GPU view, filter `gpu_count = 1`.
- History files were rewritten once to add the column (values unchanged).

## Schema version 1 (25 Nov 2026)

Breaking: column names now match the live API (unitedcompute.ai/api/v1), defined once in
`data/schema.json`. History files were rewritten once in the new format.

| Old | New |
|---|---|
| `cloud`, `cloud_name` | `provider_id`, `provider_name` |
| `gpu` | `gpu_id` |
| `tier` (`secure` / `community`) | `cloud_type` (`datacenter` / `community`) |
| `list_price`, `price_now` | `list_price_per_hour`, `price_per_hour` |
| `stock` | `stock_level` |
| `last_checked_at`, `last_changed_at` | `checked_at`, `changed_at` |
| `regions` `{"US":"low"}` | `[{"id":"US","location":"United States","stock":"low"}]` |
| `clouds.csv` `cloud` | `id` |
| `gpus.csv` `gpu` | `id` |

New: `offer_id` (several products of one cloud can map to the same GPU), `currency`, `gpu_count`,
`provider_url`, `fresh` (offers not checked for 2 hours have no current price, as in the API),
Parquet files for every table, `daily_prices`, `index_daily`, `price_changes.parquet`,
`SCHEMA.md`. Booleans are `true`/`false`.
