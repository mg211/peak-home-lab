# Peak Home Services Lab

My marketing engineering lab. I follow one lead through the whole system, from ad click to business decision, using **Peak Home Services**, a fictional HVAC and electrical company with a live demo site.

> Peak Home Services is not a real business. All traffic is simulated and no ad spend is involved.
> The website's code lives in a separate repo: [mg211/peak-home-site](https://github.com/mg211/peak-home-site).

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
| `evidence/` | Screenshots that back up each finding |
| `reference/` | Tracking spec, measurement plan, GTM container export |
| `sql/` | Warehouse and model work (from Stage 4) |

---

Maurice Gibson · [@mg211](https://github.com/mg211)
