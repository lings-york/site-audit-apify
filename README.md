# Site Audit — Broken Links, Metadata & Sitemap

Documentation for the Apify Actor **Site Audit — Broken Links, Metadata & Sitemap** by York (Lings.York).

**Run it on Apify:** https://apify.com/lings.york/site-audit-broken-links-metadata-sitemap

Audit a website **you own or are authorized to audit** for the problems that quietly hurt it: broken internal links, missing or over-long titles and meta descriptions, missing or multiple H1 headings, images without alt text, missing canonical/lang, and dead URLs in your sitemap.

## What you get

- One dataset record per successfully audited page, with its issues and a plain-language fix for each.
- An `OUTPUT` summary in the key-value store: issue counts, the top 5 fixes, sitemap findings, and an honest failure list you can reconcile against the charge.
- Polite crawling by design: `robots.txt` is always respected (it cannot be disabled), concurrency is capped at 3, and the crawl stops if your server repeatedly blocks it (403/429). No proxy rotation, no user-agent spoofing, no login/cookie handling.

## Pricing (pay per event, no subscription)

| Event | Price | When |
| --- | --- | --- |
| `page-audited` | **$0.002 per page** | Once per unique HTML page successfully audited and written to the dataset |
| `apify-actor-start` | **$0.00005 per run** | Built-in Apify event, once per run |

**Maximum cost = $0.00005 + (maxPages × $0.002).** With the default `maxPages` of 50, a run costs **at most $0.10005** — usually less, because duplicate, failed, 4xx/5xx, non-HTML, and robots-disallowed pages are recorded in the summary and **never charged**. If every page fails, you pay only the $0.00005 actor-start event.

## How to use

Beginner example — audit up to 50 pages of your site:

```json
{
  "startUrls": ["https://example.com"],
  "confirmOwnership": true,
  "maxPages": 50
}
```

`confirmOwnership` is required: only audit websites you own or are authorized to audit. If it is not `true`, the run stops before the first request and no page is charged.

Key options: `maxPages` 1–1,000 (default 50, your cost ceiling), `maxDepth` 0–5 (default 3), `includeSubdomains`, `checkSitemap` (default on), `checkExternalLinks` (status check of up to 500 unique external links), `excludeUrlPatterns`, `onlyPagesWithIssues`, `maxConcurrency` 1–3, `maxRequestsPerMinute` 5–60. Full input/output reference is on the Apify listing linked above.

## Honest limits

- **Your site only.** This Actor does not collect personal data; it reads page metadata and link status only, and does not store full page text.
- **Server-rendered HTML.** Pages are fetched without a browser, so content rendered only by client-side JavaScript may be missed.
- **One domain per run**, up to 1,000 audited pages.
- If your server returns 403/429 repeatedly, the crawl stops (`stopReason: "blocked"`) instead of trying to get around it.
