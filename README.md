# Peak Home Services Lab

My marketing engineering lab. I follow one lead through the whole system, from ad click to business decision, using **Peak Home Services**, a fictional HVAC and electrical company with a live demo site.

> Peak Home Services is not a real business. All traffic is simulated and no ad spend is involved.
> The website's code lives in a separate repo: [mg211/peak-home-site](https://github.com/mg211/peak-home-site).

## Findings so far

1. **Leads were firing, but conversions reported zero.** `generate_lead` reached GA4 but wasn't marked as a key event. Fixed it, and confirmed the fix only counts forward: earlier leads stay unconverted. ([notes](notes/01-click.md#session-1--setup-dec-11-2026))
2. **Tagging paid social with `social` makes paid ads look free.** GA4 sorts that medium into Organic Social, so the [UTM convention](conventions/utm-convention.md) is built on GA4's actual channel rules.
3. **Campaign names have to match the ad platforms, or cost per lead can't be calculated.** Spend lives in Google Ads and Meta, leads live in the database, and the campaign name is the only key that joins them. ([convention](conventions/utm-convention.md#rules))

**How success is measured:** cost per booked job by source, not cost per lead. See the [measurement plan](reference/measurement-plan.md).

## The track: "Follow one lead"

| # | Stage | What I'm learning | Status | Notes |
|---|---|---|---|---|
| 1 | Click | UTMs and GA4 channel grouping | 🔄 In progress | [notes/01-click.md](notes/01-click.md) |
| 2 | Browser | dataLayer + GTM → GA4 | Mostly done (Module 2) | [reference/module-2-gtm-ga4.md](reference/module-2-gtm-ga4.md) |
| 3 | Server | Server-side GTM, dedupe and event IDs | Planned | |
| 4 | Warehouse | Events into tables, staging cleanup | Planned | |
| 5 | Models | First- vs last-touch attribution, budget pacing | Planned | |
| 6 | Test | A/B test a form, sample size, readout | Planned | |

Each stage ends with a note: what broke, what clicked, and how much I enjoyed it (1–5).

## What's where

| Folder | What's in it |
|---|---|
| `notes/` | One file per stage |
| `conventions/` | Naming rules (UTMs, events) |
| `reference/service-lines.md` | Service lines, job values and priority |
| `evidence/` | Screenshots that back up each finding |
| `reference/` | Tracking spec, measurement plan, GTM container export |
| `sql/` | Warehouse and model work (from Stage 4) |

---

Maurice Gibson · [@mg211](https://github.com/mg211)
