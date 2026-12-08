# Bing, Seznam and IndexNow

## IndexNow

A protocol to tell search engines immediately that a URL was added, changed or deleted.

- Participants (indexnow.org): **Bing, Seznam, Yandex, Naver, Yep, Amazon**. Submitting to one shared
  endpoint (`https://api.indexnow.org/indexnow`) is shared with the others. **Google does not use IndexNow.**
- Setup: generate a key (8-128 characters, letters, digits and dashes), publish it as `https://example.com/<key>.txt` with
  the key as the only content, then POST:

```bash
curl -X POST "https://api.indexnow.org/indexnow" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{"host":"example.com","key":"<key>","keyLocation":"https://example.com/<key>.txt",
       "urlList":["https://example.com/new-page/","https://example.com/changed-page/"]}'
```

- HTTP 200 or 202 = accepted (202: not processed yet), 403 = wrong key (Seznam's wording), 422 = understood
  but not processable (e.g. URLs of another host), 429 = rate limit. Log the responses.
- Up to 10,000 URLs per POST; wait at least 5 minutes before resubmitting the same URLs.
- Submit only after the change is live, and only URLs that changed (also deleted ones, they return 404/410).
  Bing prefers streaming small submissions over big batches.
- The key is public by design; it only proves you control the host.
- If a WAF protects the site, make sure the engines can fetch the key file.

## Bing (and Copilot)

From Bing Webmaster Guidelines:

- Same foundation for Bing search, Copilot and grounding API results; SEO fundamentals apply.
- Discovery: IndexNow, XML sitemaps (with accurate `lastmod`), internal and external links.
- Freshness: accurate `lastmod` and HTTP validators such as **ETag** help Bing detect changes.
- `noindex` removes a URL from Bing, Copilot and grounding results; `nosnippet` / `data-nosnippet` prevent
  captions and may limit Copilot citation quality.
- `noarchive` keeps content out of Copilot responses and grounding results; `nocache` limits Copilot to the
  URL, title and snippet. Old `noarchive` tags are a silent Copilot blocker; remove them if you want citations.
- Sitemaps: only canonical URLs; remove deleted or redirected URLs promptly.
- Bing Webmaster Tools: submit sitemaps, inspect URLs, see crawl and index status.

## Seznam (Czech market)

From Seznam's help for webmasters (o-seznam.cz/napoveda/vyhledavani):

- Crawler: `SeznamBot`. Seznam Webmaster tool for site owners.
- Declare the character encoding in each page (`<meta charset="utf-8">` before the title); supported:
  utf-8, utf-16, windows-1250, iso-8859-2. Other encodings are not indexed.
- Sitemap: referenced in robots.txt with an **absolute** URL (up to 100 sitemap lines); sitemaps.org format;
  priority has no effect on ranking.
- Structured data: schema.org and Open Graph are both read; Open Graph is used for preview images.
  Seznam shows rich snippets for articles, recipes, products, events, videos, films, discussion threads,
  how-to guides and **FAQ pages** (FAQPage still works on Seznam).
- Duplicate websites (two or more domains with the same content): Seznam penalizes all but one; redirect
  the copies to the main domain.
- AI answers: opt out with `Seznam-Extended`, `AI` or `MachineLearning` user-agent groups in robots.txt.
- Supports IndexNow.
- Forbidden techniques are listed in "Zakázané a nevhodné techniky" (hidden text, doorway pages,
  cloaking, link schemes): same spirit as Google's spam policies.
