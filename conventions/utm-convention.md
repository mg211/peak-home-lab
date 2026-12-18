# Peak Home Services: UTM convention

Owner: Maurice Gibson · Last updated: 2026-12-18 · New values get added here before they go live.

**In short:** every link we control gets a lowercase, hyphenated `utm_source`, `utm_medium` and `utm_campaign`. Medium decides the GA4 channel, so it must come from the table below. Campaign names match the ad platforms exactly, so spend can be joined to leads.

UTM values are stored raw in GA4 and in the site's leads table and used in SQL later, so they must be identical every time. This replaces the UTM rules in the measurement plan (§5).

## Rules
- **All lowercase.** GA4 treats `Facebook` and `facebook` as two different sources.
- **Hyphens between words.** No spaces (a space becomes `%20` in the URL).
- **Always use source, medium and campaign.**
  - `utm_content` (optional) = which ad or creative variant, e.g. `video-15s`, `photo-tech-van`
  - `utm_term` (optional) = the keyword, for search ads tagged by hand
- **utm_source = where** the click came from (platform or sender).
- **utm_medium = what kind** of traffic it is. GA4 uses this to assign the channel.
- **utm_campaign** follows the naming rules below.
- **Testing a link? Add `&test=1`.** The site saves those leads with `is_test = true`, so they stay out of reports.
- **The campaign name in Google Ads and Meta must exactly match `utm_campaign`.** That's how spend joins to leads for CPL and cost per booked job.

## Sources and mediums
| Traffic | utm_source | utm_medium | GA4 channel | Platform (for spend) |
|---|---|---|---|---|
| Google search ads | google | ppc | Paid Search | Google Ads |
| Facebook ads | fb | paid-social | Paid Social | Meta |
| Instagram ads | ig | paid-social | Paid Social | Meta |
| Google Business Profile website button | google | gmb | Organic Search | No spend |
| Email to past customers | customer-list | email | Email | No spend |
| Text to past customers | customer-list | sms | SMS | No spend |

**Why these values:**
- **Never use `social` for paid ads.** GA4 counts it as Organic Social, so paid spend looks free.
- **`fb` and `ig`, not `facebook` and `instagram`.** One Meta ad usually runs on both apps. Setting `utm_source={{site_source_name}}` in Meta's URL parameters fills in `fb` or `ig` automatically, so we use those short values everywhere. GA4 recognizes both as social sites.
- **`gmb`** isn't a GA4 medium, but `google` is a search engine, so it still lands in Organic Search. It keeps Business Profile clicks separate from regular Google searches.
- **Google Ads auto-tagging wins in GA4.** With auto-tagging on, GA4 takes campaign data from the `gclid`, not the UTMs. We still tag Google Ads links and name campaigns by this convention, so GA4, Google Ads and the leads table all agree.
- **CPL and ROAS apply only to paid rows.** No-spend rows are judged on leads and booked jobs.

## Service lines
Every campaign uses one of these. Ranking and job values live in [reference/service-lines.md](../reference/service-lines.md), not in the name, so priorities can change without renaming campaigns.

`ac-install` · `electrical-panel-upgrade` · `water-heater-replacement` · `maintenance-plan` · `hvac-repair` · `electrical-repair`

No geo in the name: Peak only serves Metro Atlanta. Add one if Peak expands.

## Campaign naming
| Campaign type | Pattern | Example |
|---|---|---|
| **Always-on** (runs until turned off) | `[service line]` or `[service line]-[detail]` | `ac-install`, `hvac-repair-emergency` |
| **Flight** (dated promo or send) | `YYYY-MM-[service line]-[detail]` | `2027-03-maintenance-plan-spring-signup` |
| **Permanent link** (never changes) | descriptive name, no date | `gbp-website-button` |

Always-on campaigns never get a date: renaming a running campaign breaks its history in the ad platform and the spend join.

## Example links
Base URL will change when the Replit deployment is renamed.

| Link | Predicted channel |
|---|---|
| `https://rapid-response-site.replit.app/?utm_source=google&utm_medium=ppc&utm_campaign=ac-install` | Paid Search |
| `https://rapid-response-site.replit.app/?utm_source=fb&utm_medium=paid-social&utm_campaign=2027-01-water-heater-replacement` | Paid Social |
| `https://rapid-response-site.replit.app/?utm_source=ig&utm_medium=paid-social&utm_campaign=2027-03-maintenance-plan-spring-signup` | Paid Social |
| `https://rapid-response-site.replit.app/?utm_source=google&utm_medium=gmb&utm_campaign=gbp-website-button` | Organic Search |
| `https://rapid-response-site.replit.app/?utm_source=customer-list&utm_medium=email&utm_campaign=2026-12-maintenance-plan-renewal` | Email |
| `https://rapid-response-site.replit.app/?utm_source=customer-list&utm_medium=sms&utm_campaign=2027-02-electrical-panel-upgrade` | SMS |

## What UTMs can't track
- **Google Local Services Ads:** Google controls the link, so no UTMs can be added. Those leads need Google's LSA reports or call tracking.
- **Angi and Thumbtack:** most leads stay inside the app and never reach the site.
- **Maintenance plans** look low-value on first-job revenue. Judge them on lifetime value (later stages).
