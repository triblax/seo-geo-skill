# Technical SEO

## Crawl and index basics

- A page is eligible for Google Search (and its AI features) only if it is indexed and can be shown with a
  snippet: Googlebot is not blocked, the page returns HTTP 200, and it has indexable content
  (Google Search technical requirements).
- Crawling and indexing are different: `robots.txt` stops crawling, not indexing. A blocked URL can still
  appear (without content) if other pages link to it. To keep a page out of results use
  `<meta name="robots" content="noindex">` or the `X-Robots-Tag` header, and do **not** block it in robots.txt
  (Googlebot must fetch the page to see the noindex).
- Googlebot finds new URLs mostly through links. A page with no internal links (orphan) is found late or never.
- Google primarily indexes the **mobile version** of a page (mobile-first indexing): content, links and
  structured data must be present on mobile, not only on desktop.

## robots.txt

- One file at the root of each host (`https://example.com/robots.txt`, a subdomain needs its own).
- The most specific `User-agent` group wins; a bot follows **only** its own group, not `*` in addition.
  If you add `User-agent: Googlebot / Allow: /`, the disallows listed under `*` no longer apply to Googlebot.
- List sitemaps with absolute URLs: `Sitemap: https://example.com/sitemap.xml` (Seznam requires the
  absolute URL; Google and Bing accept it too).
- Do not block CSS or JS needed to render the page.
- AI crawler rules: see `ai-search-geo.md`.

## Canonical and duplicates

- Each indexable page: `<link rel="canonical" href="absolute URL of itself">`.
- One URL per content: decide on trailing slash, `www`, `https`; redirect the other variants (301).
- Parameters that do not change content (tracking, sorting) should canonicalize to the clean URL.
- Use permanent redirects (301/308) for moved content; Bing: use 302 only for short-term moves (less than
  about 2 days).
- Several domains with the same content: pick one and redirect the rest; Seznam warns that duplicate
  websites are penalized except the main one.
- Multilingual sites: one URL per language, linked with `hreflang` (each version lists all versions
  including itself); avoid automatically redirecting visitors between language versions.

## Sitemaps

- Google **ignores** `<priority>` and `<changefreq>`.
- Google uses `<lastmod>` **only if it is consistently and verifiably accurate**: the date of the last
  significant change of the page content, W3C Datetime format (`2026-12-08` or with time and timezone).
- Bing uses `lastmod` as a freshness signal. Bing: list only canonical URLs that return 200 and remove
  deleted or redirected URLs promptly.
- Seznam: priority has no influence on ranking, but SeznamBot uses it to decide crawling inside the site,
  so on sites that care about Seznam keep meaningful relative priorities instead of deleting them.
- Limits: 50,000 URLs or 50 MB uncompressed per file; use a sitemap index above that. One host per sitemap.
- Practical way to keep lastmod honest on a static site: take the date of the last git commit that
  touched the page's files (uncommitted change = today) and regenerate the sitemap from a script.
  Caveat: when a repo was imported recently, the first commit date is not the true last-change date.

## HTTP caching and validators (ETag / Last-Modified)

Bing explicitly recommends accurate `lastmod` **and** HTTP validation headers such as ETags so it can
detect changes. Validators also save bandwidth for every crawler.

- `ETag` computed from the response body (e.g. a hash of the rendered HTML) is always exact.
  Answer `304 Not Modified` with an empty body when `If-None-Match` contains the same tag.
- Apache `mod_deflate` appends `-gzip` to the ETag (`"abc-gzip"`); strip it before comparing, or the
  304 never happens.
- `Last-Modified` from file modification times is only safe when the HTML depends on nothing else.
  If the page prints the current date or year, do not answer 304 based on `If-Modified-Since`.
- Long `Expires` / `max-age` on HTML (days) means visitors and some crawlers keep an old version after
  a deploy. Use short HTML caching plus validators; keep long caching for versioned CSS/JS/images.

## JavaScript and rendering

- Google renders JavaScript, but it is more complex and slower. Put the main content, links, title,
  meta robots, canonical and JSON-LD in the **initial server HTML**.
- Many AI crawlers fetch raw HTML and do not run JavaScript (common observation; not documented by
  every operator). Server-rendered content is the safe choice for both.
- JS that only filters or enhances already-rendered content is fine.
- Canonical, robots meta and structured data must not differ between raw and rendered HTML.

## Size limits

- Googlebot fetches the **first 2 MB** of each supported file (HTML, and separately each CSS/JS file);
  PDFs: first 64 MB. Content after the limit is not indexed. Check `curl -s URL | wc -c`.

## Core Web Vitals

Thresholds for a good experience, measured at the **75th percentile** of page loads, separately for
mobile and desktop (web.dev):

| Metric | Good | Measures |
|---|---|---|
| LCP (Largest Contentful Paint) | <= 2.5 s | loading |
| INP (Interaction to Next Paint) | <= 200 ms | responsiveness (replaced FID) |
| CLS (Cumulative Layout Shift) | <= 0.1 | visual stability |

Page experience is one of many signals; it does not outrank relevance and helpfulness.
Typical fixes: compressed and correctly sized images with width/height, self-hosted fonts with
`font-display: swap`, no layout-shifting ads without reserved space, little blocking JS.

## Bot protection and firewalls (WAF)

A WAF, CAPTCHA or bot filter is a common cause of "the page is fine but not indexed / not cited".

- Verify search crawlers by **published IP ranges or reverse + forward DNS**, never by the User-Agent alone
  (fake Googlebots are common). Google, Bing, OpenAI, Anthropic, Perplexity and Apple publish IP lists or
  verification methods.
- Never block `/robots.txt` itself; a crawler that cannot read it cannot follow your rules.
- Allow verified search crawlers (Googlebot, Bingbot, SeznamBot, DuckDuckBot, and the AI search bots you want);
  rate-limit rather than block minor engines.
- Challenge pages (JS checks, CAPTCHAs) must never be shown to verified crawlers.
- After any change, test as the bot: server logs, Search Console URL Inspection, Bing URL Inspection.
- User-triggered fetchers (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) read a page when a person
  asks an assistant about it. Blocking them means the assistant cannot read or link the page; Anthropic
  says blocking `Claude-User` may reduce visibility in user-directed search. See `ai-search-geo.md`.
- Do not test a WAF by spoofing the Googlebot User-Agent from your own IP: a correct WAF blocks it, which
  proves nothing. Use Search Console URL Inspection, Bing URL Inspection and server logs.
