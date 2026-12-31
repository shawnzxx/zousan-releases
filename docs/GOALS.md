# Project Goals: findability of https://zousan.app

**Status: proposed. The owner has not approved these goals yet.**

Every goal has a metric, a baseline, a target, and a guardrail. Ordering = priority when goals conflict.

## Project goals

### G1 — Someone who searches for Zousan by name finds zousan.app

- **Metric:** whether Google has indexed `https://zousan.app/` (yes/no), and its position for the queries `zousan postgresql` and `zousan app`.
- **Baseline:** not found in Google: the owner searched `zousan` and did not see the site (reported 2026-12-31). The domain went live that day. Index state in Search Console is not measured yet (no property).
- **Target:** indexed by 2027-01-14; in the top 3 for `zousan postgresql` by 2027-01-31. The bare word `zousan` is not a target: it is a common Japanese word (ぞうさん).
- **Guardrail:** false or unreleased feature claims on the page: 0.
- **Method:** Search Console > URL Inspection for `https://zousan.app/`; the two queries in a private window; compare the page with `README.md`.

### G2 — People looking for a PostgreSQL client come across Zousan

- **Metric:** Search Console impressions and clicks over 28 days, for queries containing `postgres`.
- **Baseline:** 0 (the domain went live 2026-12-31).
- **Target:** 100 impressions and 10 clicks in a 28-day window by 2027-03-31.
- **Guardrail:** G1 position for `zousan postgresql` does not get worse.
- **Method:** Search Console > Performance > Search results, query filter `postgres`, last 28 days.

### G3 — Other sites link to zousan.app

- **Metric:** linking domains.
- **Baseline:** not measured (needs Search Console). Known: the README of this repository links to the site; the repository's "Website" field still points to the retired `workers.dev` address (2026-12-31).
- **Target:** 5 linking domains by 2027-03-31.
- **Guardrail:** paid or bulk-submitted links: 0.
- **Method:** Search Console > Links > Top linking sites.

## Subsystem goals

### Website (`site/public`) → serves G1, G2

- **Metric:** failing checks out of 4: `/zh/` returns 200; `/` declares `hreflang`; the sitemap lists both home pages; `/` has a `WebSite` name in structured data.
- **Baseline:** 4 of 4 failing (measured 2026-12-31 on the live site).
- **Target:** 0 failing after the next deploy.
- **Guardrail:** `/` with its stylesheet and images stays under 850,000 bytes (baseline 814,632).
- **Method:**

  ```bash
  curl -s -o /dev/null -w '%{http_code}\n' https://zousan.app/zh/
  curl -s https://zousan.app/ | grep -c 'hreflang='
  curl -s https://zousan.app/sitemap.xml | grep -cE '<loc>https://zousan.app/(zh/)?</loc>'
  curl -s https://zousan.app/ | grep -c '"WebSite"'
  for f in "" style.css assets/{icon.png,favicon.png,hero-dark.webp,sql.webp,plan.webp,ai.webp,quick-open.webp}; do curl -s "https://zousan.app/$f"; done | wc -c
  ```

## Met goals

None yet.
