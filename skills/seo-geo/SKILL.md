---
name: seo-geo
description: >-
  Search engine optimization (SEO) and AI-search optimization (GEO/AEO) grounded in the official
  documentation of Google, Bing, Seznam, Apple and the AI crawler operators. Use when building, reviewing or
  debugging a page or site for search visibility: titles, meta descriptions, headings, internal links,
  canonical, noindex, robots.txt, sitemaps and lastmod, IndexNow, hreflang, schema.org / JSON-LD, Search
  Console, "page not indexed", E-E-A-T and YMYL (health, money), AI-generated content, Core Web Vitals,
  HTTP caching and firewalls when they affect crawling, and visibility in Google AI Overviews / AI Mode,
  Bing Copilot, Apple Siri / Spotlight / Safari, ChatGPT search, Perplexity and Claude. Also use to judge SEO/GEO advice (llms.txt, FAQ
  schema, chunking, "GEO scores"), even when the user only asks "is this SEO friendly?".
---

# SEO + GEO

Rules marked as such come from official documentation (`references/sources.md`, verified 2026-12-08).
Everything else is labelled **heuristic**. Search engines change fast: re-check a source before relying on
it for an important decision if the date is older than ~3 months for AI crawler details and ~6 months for
the rest. Never present a heuristic or a third-party statistic as an official rule.

## Core idea

Optimizing for AI search **is** SEO. Google, Bing (Copilot) and the AI search engines build on the same
crawl, index and ranking foundations. There is no special file, markup or writing style that unlocks AI
answers. What works: content people find useful and that is not available everywhere else, a clean
technical base, honest signals of who is behind it, and letting the right crawlers in.

## Scale to the request

- A narrow question ("is llms.txt worth it?", "write a title for this page"): answer it and read only the
  relevant reference.
- An audit, launch or "why is this not indexed": walk the layers below in order.

## Layers (for audits and launches)

Stop at a layer that is broken: a perfect title does not matter on a page Googlebot cannot fetch.

1. **Context.** Page type (article, hub/list, tool, product, local business), language and market
   (Google everywhere, Bing + Copilot, Seznam for Czech, ...), topic sensitivity (YMYL: health, finance,
   safety, law), how it is built and deployed.
2. **Crawl and index** (`references/technical.md`). HTTP 200 with the content in the raw HTML; robots.txt
   and meta robots allow it; canonical points to itself or deliberately to the original; in the sitemap
   with an accurate `lastmod`; bot protection lets verified search crawlers through; mobile version complete.
3. **On-page** (`references/on-page.md`). Unique title and meta description, one clear main heading,
   heading hierarchy, main content first, descriptive internal links both ways (hub <-> detail pages).
4. **Structured data** (`references/structured-data.md`). Only types the target engines use, matching the
   visible content, JSON-LD in the initial HTML, consistent dates.
5. **Trust / E-E-A-T** (`references/eeat-ymyl.md`). Who is behind it, how it was made, why it exists.
   Much stricter for YMYL topics.
6. **AI search / GEO** (`references/ai-search-geo.md`). Search Console "Search generative AI" setting, AI
   crawler policy per bot purpose, content that is easy to quote.
7. **Other engines** (`references/bing-seznam-indexnow.md`, `references/apple.md`). IndexNow, Bing
   (noarchive/nocache and Copilot), Seznam, Apple (Applebot, Siri, Spotlight, Safari, Apple Intelligence).
8. **Experience and speed** (`references/technical.md#core-web-vitals`). LCP, INP, CLS.
9. **Measure.** Search Console (incl. generative AI reports), Bing Webmaster Tools, Seznam Webmaster,
   server logs. Without measurement, changes are guesses.

Checklist: `references/checklist.md`. Advice found online or in other tools: check `references/myths.md`.

## Evidence and reporting

- Report title, canonical, meta robots, HTTP headers and JSON-LD **only if you saw them** in the raw HTML
  or headers (e.g. `curl -sD - URL`). Web fetch tools that return Markdown drop `<head>`, headers and
  scripts; if you only have such output, say so and ask for the source instead of guessing.
- Do not test a firewall by spoofing the Googlebot User-Agent; a correct WAF blocks the fake. Use Search
  Console / Bing URL Inspection and server logs.
- Order findings by impact: blockers (not indexable, blocked crawler) > ranking and trust > nice to have.
- Each finding: what is wrong, the evidence (URL, header, HTML line, tool output), the fix, the source.
- Say plainly what you could not check (no Search Console access, login, JS-only content).
- Prefer one concrete change the user can make today over a long generic list.

## When you write titles, descriptions, JSON-LD or alt text

Google asks that AI-generated content, **including metadata** (titles, meta descriptions, structured data,
image alt text), is fact-checked and reviewed before publishing. Write metadata only from the page's real
content, never invent facts, prices, ratings, authors or dates, and tell the user what to verify.

## Rules that are easy to get wrong

- Titles and meta descriptions have **no fixed length limit**; Google truncates to the device width.
  ~50-60 / ~120-155 characters are heuristics against truncation.
- Google **ignores** `<priority>` and `<changefreq>` and uses `<lastmod>` only if it is consistently and
  verifiably accurate. Never bump lastmod or a visible "updated" date without a real content change.
  (Seznam uses priority for crawling inside a site; do not strip it from sites that care about Seznam.)
- **FAQ rich results are gone from Google Search** (since 2026-05-07), HowTo since 2023. Do not add them
  for Google, and do not remove existing valid markup: it is harmless and Seznam still shows FAQ and how-to
  snippets.
- `Google-Extended` controls Gemini training and grounding in non-Search Google AI products. It has **no
  effect** on Google Search, AI Overviews or AI Mode.
- AI search bots and AI training bots are different user agents. Blocking `GPTBot` or `ClaudeBot`
  (training) does not affect ChatGPT or Claude search. Blocking `OAI-SearchBot` keeps a site out of ChatGPT
  search answers; blocking `Claude-SearchBot` may reduce visibility in Claude search. Blocking user-triggered
  fetchers (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) stops assistants from reading the page when
  a user asks about it.
- A named `User-agent` group in robots.txt **replaces** the `*` group for that bot; adding
  `User-agent: Googlebot / Allow: /` silently drops all `*` Disallow rules for Googlebot.
- Bing: `noarchive` keeps content out of Copilot answers; `nocache` limits Copilot to URL, title, snippet.
- Apple: without an `Applebot` group, Applebot follows the `Googlebot` group; `Applebot-Extended` only
  controls training and is not a ranking factor; `nosnippet` keeps content out of Apple AI answers.
- Googlebot processes only the **first 2 MB** of each HTML/CSS/JS file (PDF: 64 MB).
- Google indexes the **mobile** version first.
- AI-made content is not penalized for being AI-made; low-value, inaccurate or mass-produced pages are
  ("scaled content abuse"). For YMYL topics, accuracy and expert consensus are required.
- Structured data must describe content that is visible on the page.

## Never do

- Cloaking: showing crawlers materially different content than users.
- Doorway pages or many near-identical pages for keyword variants; "fan-out" pages written for AI queries.
- Hidden text, keyword stuffing, fake reviews, fake authors or credentials, buying links or "mentions".
- Fake freshness (date changes without content changes).
- Prompt-injection text aimed at AI crawlers or hidden "AI agent" instructions in pages.
- Blocking CSS/JS needed to render the page, or blocking `/robots.txt` in a firewall.

## References

| File | Contents |
|---|---|
| `references/technical.md` | crawl, index, mobile-first, robots.txt, canonical, redirects, hreflang, sitemaps, ETag caching, JS, size limits, Core Web Vitals, bot protection |
| `references/on-page.md` | titles, descriptions, headings, content, internal linking, hub pages, URLs |
| `references/structured-data.md` | which types still matter, JSON-LD patterns, dates, deprecated features |
| `references/eeat-ymyl.md` | E-E-A-T, Who/How/Why, YMYL, AI-generated content |
| `references/ai-search-geo.md` | Google AI features, Search Console control, AI crawler table, robots.txt example, quotable content, shops and local |
| `references/bing-seznam-indexnow.md` | Bing and Copilot, Seznam, IndexNow |
| `references/apple.md` | Applebot, Apple Search ranking factors, Siri / Spotlight / Safari, Apple AI answers, Apple Business |
| `references/myths.md` | popular advice that is wrong, outdated or unproven |
| `references/checklist.md` | launch / review checklist |
| `references/sources.md` | official sources with verification date |
