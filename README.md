# Harrier Data — harrierdata.com

Harrier Data turns public records into clean, callable lead lists.
Dataset #1 is **City of Austin building permits**, sold to roofers and
remodelers as **New Job Leads**.

- Site: https://harrierdata.com
- Roofer product: https://newjobleads.harrierdata.com
- Permits dataset: https://permits.harrierdata.com
- Future API: https://api.harrierdata.com

## What the site is

A single self-contained static page (`index.html`, exported from the
Permit Hub, v9, 2026-12-01). It shows:

- Austin permits, last 7 days: **342 residential permits, 92.4% with a
  contractor phone** (Dec 1, 2026 pull)
- Test list: **54 roofing + remodel leads, 53 with a phone**
  (roofing 14, remodel/addition 41)
- Pricing: **$99 one-time list / $19/mo**
- A redacted sample list, the City of Austin open-data source
  (dataset `3syk-w9eu`), and an honest note: the phone on a permit is
  usually the **contractor's**, not the homeowner's. No homeowner
  phones, public records only.
- The lead logic: the name on a remodel permit is usually the general
  contractor who filed it, not the roofer. The GC hires subs after the
  permit is issued, so a roofer can bid the roof portion before work
  starts — underbid the GC's usual sub and save the GC / owner money.

Lead freshness: both pulls are a rolling 7-day window, so lists
overlap heavily. Dec 1 vs Nov 29 test lists: 43 of 54 permits repeat,
only **11 are truly new** (10 issued Nov 30). Weekly lists must be
**new-only since last week**, de-duplicated by permit number — never
sell the same leads twice to the same buyer.

## Workflow — GitHub is source of truth, Linode is the running copy

Same workflow as the trading engine (`ajearland/ra-engine`):

1. Pull latest / check a clean tree first.
2. Work on a branch, show the diff, push the branch and open a PR.
3. Merge, then pull on Linode.

- Live site on Linode: `/var/www/harrierdata` (nginx, Ubuntu 24.04)
- Automation scripts on Linode: `/root/harrier_data/`
  (`austin_weekly.py` — weekly pull, dated raw CSV, roofing + remodel
  test list, new-only list; see `AUTOMATION_DEPLOY.md` in the
  permit project files. No cron set yet, no emails sent.)
- DNS / TLS: DNS stays at Spaceship (harrierdata.com, www, newjobleads, permits, api → A 69.164.223.136). SSL via Let's Encrypt / certbot on Linode. Cloudflare is optional later, if needed — not used for launch.

## Do not touch

- `ajearland/ra-engine` — the trading engine. Separate repo, separate
  Linode directory (`/root/ra_engine`). Nothing in this repo affects it.
