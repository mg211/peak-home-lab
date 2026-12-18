# Peak Home Services: service lines

Lookup table for campaign service lines (see [conventions/utm-convention.md](../conventions/utm-convention.md)). Values are **practice assumptions** for a fictional company. In Stage 4 this becomes a SQL table joined to leads by service line.

| Priority | Service line | Avg job value | Revenue type | Why it ranks here |
|---|---|---|---|---|
| 1 | `ac-install` | $8,500 | One-time | Biggest ticket; one job pays for a month of ads |
| 2 | `electrical-panel-upgrade` | $2,800 | One-time | Highest-value electrical job |
| 3 | `water-heater-replacement` | $2,200 | One-time | Urgent need, so buyers decide fast and convert well |
| 4 | `maintenance-plan` | $240 / year | Recurring | Low upfront, but feeds future repairs and installs |
| 5 | `hvac-repair` | $450 | One-time | High volume; how most customers start with Peak |
| 6 | `electrical-repair` | $350 | One-time | High volume, lowest ticket |

Repairs are most of the job count and installs most of the revenue, which blends to roughly the measurement plan's $1,200 average job value.
