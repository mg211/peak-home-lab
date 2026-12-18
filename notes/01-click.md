# Stage 1: Click — working notes

Rough notes, logged session by session. Session 5 turns them into the stage write-up.

## Session 1 — Setup (Dec 11, 2026)

**Done**
- Repo renamed `peak-home-tracking` → `peak-home-lab`; real folders added; duplicate `README.MD` removed (PR #9 merged)
- GA4 collecting on the live site, confirmed in Realtime from my phone on cellular

**Findings**
1. **How tracking loads:** GTM only (`GTM-W7FQJSCX`): the `gtm.js` script plus the `<noscript>` fallback, no direct `gtag/js?id=G-`. GA4 runs as a tag inside the container, so no double page views.
2. **Paid Search without Google Ads:** Traffic acquisition (Nov 13–Dec 10) showed 1 Paid Search session even though there's no Ads account. GA4 assigned the channel from the UTM alone (likely a Module 2 test link with `utm_medium=cpc`).
3. **First user source ≠ this visit:** Realtime showed `google` for a direct visit. "First user source" is how that device first ever reached the site, not this session. Three scopes: first user / session / event. (Matters in Stage 5.)
4. **`generate_lead` fired but wasn't a key event.** Key events showed "No data available," so conversions were reporting as zero. Marked it under Admin → Data display → Key events. After a new test lead: `generate_lead` 3, Key events 1. Marking only counts forward; earlier leads stay unconverted.
   - Almost created a *new* `generate_lead` from `form_submit` + URL. That would have double-counted every lead. Fix = mark the existing event, don't recreate it.
5. **Duplicate-lead protection works:** 4 thank-you views vs 3 `generate_lead`. A reload didn't count as a second lead (one-time token).

**Evidence to save:** before/after Realtime screenshots → `evidence/stage-1/`

**What clicked:** 
   - User sources and setting up key events in GA4
**What confused me:** 
   - How this effects larger strategy and what syntax or set up errors may be plaguing businesses. 
## Session 2 — UTM convention (Dec 11–18, 2026)

Wrote [`conventions/utm-convention.md`](../conventions/utm-convention.md) and [`reference/service-lines.md`](../reference/service-lines.md).

**Lessons**
1. Source = *where* the click came from, medium = *what kind* of traffic. Mixing them (`google-ppc`) is the most common UTM mistake.
2. `social` as a medium makes paid ads count as Organic Social. Paid needs `cpc`/`ppc`/`paid-*`.
3. Campaign names must match the ad platforms exactly, or spend can't be joined to leads for CPL.
4. Service lines follow the owner's revenue buckets; priority lives in a lookup table, not the name.
5. Always-on campaigns get no date (renaming breaks history); dated names are for flights.
6. Meta's `{{site_source_name}}` fills `fb`/`ig`, so the convention uses those values.
7. UTMs only decide the *channel*. What the visitor did (form, call) comes from events.

**What clicked:** 
I enjoyed this sections, I see alot of this in my work. I would hope to be able to either bring this to a in-house or continue to learn more about strategies that agencies use to be successful. 
**What confused me:** 

## Session 3 — Clean traffic (Dec 18, 2026)

**Part A: leads table** ([screenshot](../evidence/stage-1/session-3-leads-table-utms.jpg))

| Link | Predicted channel | GA4 channel | Lead row has UTMs? |
|---|---|---|---|
| google / ppc / ac-install | Paid Search | *(check Dec 19)* | ✅ lead 47 |
| fb / paid-social / 2027-01-water-heater-replacement | Paid Social | *(check Dec 19)* | no form test |
| ig / paid-social / 2027-03-maintenance-plan-spring-signup | Paid Social | *(check Dec 19)* | no form test |
| google / gmb / gbp-website-button | Organic Search | *(check Dec 19)* | no form test |
| customer-list / email / 2026-12-maintenance-plan-renewal | Email | *(check Dec 19)* | ✅ lead 48 |
| customer-list / sms / 2027-02-electrical-panel-upgrade | SMS | *(check Dec 19)* | no form test |

**Findings from the leads table**
1. Both test leads saved `utm_source`, `utm_medium`, `utm_campaign` and the full landing page. The site carries UTMs from the first page to the saved lead.
2. **Service values don't match the campaign service lines.** Lead 47 came from `ac-install` but the form says `both`; lead 48 came from `maintenance-plan-renewal` but the form says `electrical`. The form only offers hvac / electrical / both / emergency / heating, so form service can't be joined to the six service lines. **Fixed Dec 18:** the form now uses the six service-line slugs plus `other`. Older leads keep the old values (Stage 4 mapping).
3. **Older leads use the old convention** (`cpc`, underscores like `hvac_atl_tuneup`, `atl_ac_repair`). Real accounts look like this too: Stage 4 cleanup will have to map old values to the new ones.
4. **My test leads have `is_test = false`.** The measurement plan excludes `is_test` leads from reports, so these tests would count as real leads. **Fixed Dec 18:** landing with `?test=1` saves leads with `is_test = true` and adds `test_lead: true` to `generate_lead`.

**Part B: GA4 channels** — check Traffic acquisition on Dec 19 (Session source / medium + Session default channel group).

## Rapid Response cleanup list
- [x] GA4 data stream renamed to Peak Home Services
- [x] Live URL kept as `rapid-response-site.replit.app`; set at first publish. Visitors see the Peak Home Services brand; renaming would break every existing link.
- [x] `exports/rapid-response-portfolio-blog.docx` removed from the site repo (archived in `reference/archive/`)
- [x] GA4 account/property renamed to Peak Home Lab
