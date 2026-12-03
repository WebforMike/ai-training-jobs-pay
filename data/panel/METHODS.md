# Methods note: monthly panel of listed AI training pay

The panel flattens AI Training Pay's frozen monthly reports (2026-10, 2026-11, 2026-12). Each report is computed once, on the 1st of the month, from that day's snapshot of open roles read from the platforms' public job boards. The full method is on the methodology page: https://www.aitrainingpay.com/methodology. Each edition, with its own method text and corrections, is at https://www.aitrainingpay.com/reports/<month>.

## What the figures are

Listed pay: what the listing states, not what anyone was paid. Rates are hourly, in US dollars.

## How rates are parsed

- A range is used as listed; a single fixed figure counts as both ends. Medians and percentiles use the midpoint of each range.
- Salaried roles are converted at 2,080 hours a year.
- Per-task, per-unit and one-time pay is left out of hourly figures. When a per-task listing states an hourly equivalent, that figure is used.
- Pay in other currencies is left out, not converted.

## "Up to" ceilings are kept apart

A listing that gives only "up to $X an hour" has no knowable midpoint, because the work can pay anything below it. From method 2 on, these roles are counted in `ceiling_roles`, summarized by `ceiling_median_usd`, and left out of `median_usd`, `p25_usd` and `p75_usd`. Never compare a ceiling median with a midpoint median; compare ceilings with the top of listed ranges.

## Reposts counted once

OpenTrain AI lists roles from other platforms. From method 3 on, an OpenTrain listing with the same title and identical pay as a role on the platform that posted it is counted once, under that platform. The rule is in lib/dedupe.ts of the site's code and described on the methodology page.

## Methods by edition

- 2026-10: published under method 1; restated under method 2 on 2026-10-29.
- 2026-11: published under method 2; restated under method 3 on 2026-11-18.
- 2026-12: published under method 3.

## Restatements

- 2026-10 (method 2, 2026-10-29): Recomputed from the same snapshot with Handshake AI's rates treated as ceilings ('Up to $X/hr'), which have no midpoint and are left out of medians.
- 2026-11 (method 3, 2026-11-18): Recomputed from the same snapshot with two fixes made on November 18, 2026: OpenTrain AI listings that say "Up to $X per hour" are ceilings and left out of medians, and OpenTrain listings that repeat another platform's role (same title, identical pay) are counted once, under the platform that posted it.

Restated rows cover overall, platform and field only. Language, credential and pay band rows for a restated month are the published figures under that month's original method; `use_for_series` is 1 on them because no restated figure exists.

## Known corrections

Corrections made after an edition was published. The headline figures never change; each correction says what did. The corrections policy is at https://www.aitrainingpay.com/about#corrections.

- 2026-11 (2026-11-01): The headline figures are unchanged. The top-paid roles list had included two Handshake AI "up to" ceilings; it now uses midpoints only, like every median here. October's field figures in the month-over-month comparison now use the field categories in use since October 28, so each field is compared under the same definition in both months, and a move is shown only when both months have at least 10 priced roles. The language finding now names all three languages tied for the lowest median.

Other changes that affect comparisons across months:

- Field categories changed on October 28, 2026. The November edition's month-over-month field comparison uses the newer categories for both months.
- Credentials are read as required or preferred from the December 2026 edition on. Credential rows before December counted preferred credentials too.
- Coverage grew between editions (new platforms were added, and micro1 went from 24 hand-picked roles in October to its full board). Overall and field rows mix platforms that changed; for like-for-like moves use platform rows, or each edition's own same-scope comparison on its report page.

## Limits

Roles that state no pay are counted in `roles` but in no pay figure. Platforms behind a login are not covered.
