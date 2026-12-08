# Launch / review checklist

Copy the list, tick what passes, note evidence for what fails. Blockers first.

## Blockers (check first)

- [ ] URL returns 200 (not a redirect chain, not a soft 404); HTTPS works.
- [ ] Main content, links, title and JSON-LD are in the raw HTML (`curl -s URL`), not only after JS.
- [ ] Mobile version has the same content, links and structured data (mobile-first indexing).
- [ ] Not blocked by robots.txt; no unintended `noindex` (meta or `X-Robots-Tag`).
- [ ] Canonical points to the page itself (absolute URL) or deliberately to the original.
- [ ] Bot protection lets verified Googlebot, Bingbot (and SeznamBot / AI search bots you want) through:
      check server logs or URL Inspection, not just a browser.
- [ ] HTML under 2 MB.

## Discovery

- [ ] Linked from at least one indexed page (navigation or hub), within a few clicks of the home page.
- [ ] In the XML sitemap with an accurate `lastmod`; sitemap listed in robots.txt (absolute URL).
- [ ] New or changed URL submitted: IndexNow (Bing, Seznam, ...), Search Console URL Inspection (Google).

## On-page

- [ ] Unique, descriptive `<title>` in the page language (important words first).
- [ ] Unique meta description that summarizes or answers.
- [ ] One clear main heading (single H1 is a safe convention); logical H2/H3; main content first.
- [ ] Content is original and useful, not a copy of other pages; facts accurate and current.
- [ ] Descriptive internal links in the content, both directions for hub/detail pages; no internal nofollow.
- [ ] Images: `alt`, `width`/`height`, modern format, lazy-load below the fold.
- [ ] `lang` attribute, `<meta charset="utf-8">` early in `<head>`, mobile viewport.

## Structured data

- [ ] JSON-LD valid (Rich Results Test), matches visible content, absolute URLs.
- [ ] Only types with value: BreadcrumbList, Article (+author, dates), Product, Recipe, LocalBusiness, ...
- [ ] No new FAQPage/HowTo expecting Google rich results (keep existing valid markup; Seznam uses it).
- [ ] Visible date and `dateModified` agree; changed only on real updates.

## Trust (E-E-A-T)

- [ ] Clear who is behind the site (About, contact) and who wrote the content (byline, author page) where expected.
- [ ] YMYL: accurate, consistent with expert consensus, sources, disclaimer, real update dates.

## AI search

- [ ] Search Console > Settings > Search generative AI = Include (unless deliberately excluded).
- [ ] robots.txt and WAF agree on AI bots: search bots (OAI-SearchBot, Claude-SearchBot, PerplexityBot)
      and user-triggered fetchers vs. training bots (GPTBot, ClaudeBot, Applebot-Extended) according to
      the owner's decision; `/robots.txt` itself is never blocked.
- [ ] No `nosnippet` on main content unless intended; no `noarchive`/`nocache` if you want Bing Copilot
      citations (Bing: noarchive keeps content out of Copilot, nocache limits it to URL, title, snippet).
- [ ] Apple: Applebot allowed (or a Googlebot group it can follow); `nosnippet` only where Apple AI answers
      are unwanted; paywalled pages marked `isAccessibleForFree: false`.
- [ ] Sections start with direct answers; descriptive headings; facts with sources (heuristic).

## Speed and experience

- [ ] LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 (75th percentile, field data if available).
- [ ] HTML has ETag (or Last-Modified) and answers 304 to a matching revalidation; HTML is not cached for days.
- [ ] No intrusive interstitials; ads have reserved space.

## After launch

- [ ] Search Console and Bing Webmaster Tools: indexing status, errors, queries, AI performance.
- [ ] Server logs: crawler hits and status codes per bot.
- [ ] Re-check this list after redesigns, migrations and WAF changes.
