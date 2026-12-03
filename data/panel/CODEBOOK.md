# Codebook: monthly panel of listed AI training pay

File: `panel.csv` (UTF-8, comma separated, one header row). One row per month x basis x dimension x value.

| Column | Type | Meaning |
|---|---|---|
| month | YYYY-MM | Report edition. Each edition is frozen on the 1st of the month from that day's listings snapshot. |
| as_of | date | Date of the listings snapshot the edition was computed from. |
| basis | text | `published`: the figures as released. `restated`: the same snapshot recomputed later under a newer method (see METHODS.md). Published figures are never changed. |
| method | integer | Counting method. 1 = "up to" ceilings counted as fixed rates. 2 = ceilings kept out of medians and counted separately. 3 = method 2 plus OpenTrain AI "up to" pay read as ceilings and OpenTrain reposts of other platforms' roles counted once. |
| use_for_series | 0/1 | 1 on the one row per month, dimension and value to use for a time series: the restated row where one exists for that value, else the published row. Restated rows exist only for overall, platform and field, and a group can appear in one basis and not the other because the group minimums are applied to each. |
| dimension | text | `overall`, `platform`, `field`, `language`, `credential` or `pay_band`. |
| value | text | The group's id: platform id (`mercor`), field id (`law`), language name (`Spanish`), credential id (`phd`, `masters`, `md`, `native`, `none`), pay band (`0-25`, `200+`), or `all` for overall. |
| label | text | Readable name. Platform and field labels are the names in use when the file was generated; ids are stable. |
| roles | integer | Open roles in the group. For `pay_band`: roles with a stated rate whose midpoint falls in the band. |
| roles_with_rate | integer | Roles stating a range or fixed hourly rate (the ones that enter medians). Blank for pay bands. |
| median_usd | number | Median of range midpoints, US dollars an hour. Blank when no role states a rate. |
| p25_usd | number | 25th percentile of range midpoints. |
| p75_usd | number | 75th percentile of range midpoints. |
| ceiling_roles | integer | Roles that state only an "up to $X an hour" ceiling. Blank under method 1, which did not separate them. |
| ceiling_median_usd | number | Median of those ceilings, kept apart from `median_usd`. Blank when there are none or under method 1. |

## Groups included

- `platform`: every platform with at least 1 role stating a rate or a ceiling.
- `field`: fields with at least 5 roles stating a rate, or 5 ceilings.
- `language`: languages with at least 3 roles stating a rate, or 3 ceilings.
- `credential`: roles whose listing requires the credential (`none` = no degree or license required). The December 2026 edition is the first on the required-vs-preferred rules, so credential rows before it are not comparable with it.
- `pay_band`: $25 bands of range midpoints, $200 and up in one band.

Groups under these minimums do not appear in that month. A missing row is not zero.

## Percentiles

Nearest-rank on the sorted midpoints (index floor(n x p)), rounded to the nearest $0.50. Small groups give coarse percentiles; check `roles_with_rate` before comparing.

## Citation

AI Training Pay (2026). Monthly panel of listed AI training pay. https://www.aitrainingpay.com/research/monthly-panel. CC BY 4.0.
