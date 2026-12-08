# Apple: Applebot, Apple Search, Siri, Spotlight, Safari, Apple Intelligence

Source: Apple "About Applebot" (support.apple.com/en-us/119829, published 2026-09-04) and Apple Business.

## What Applebot feeds

- Search technology in Spotlight, Siri and Safari (search results and suggestions for Apple users worldwide).
- Possibly training of Apple foundation models (Apple Intelligence, Services, Developer Tools), unless
  `Applebot-Extended` is disallowed.
- Context for AI-generated answers in Apple products (e.g. broad world-knowledge answers in Siri and
  Search, which may link to sources).

## Crawler and verification

- User agent contains `Applebot` (desktop and mobile Safari-like strings). Verify by reverse DNS
  (`*.applebot.apple.com`, forward-confirmed) or the published CIDR list
  (`http://search.developer.apple.com/applebot.json`), not by the User-Agent alone.
- `iTMS` (Apple Podcasts) ignores robots.txt but only fetches URLs registered in Apple Podcasts.

## robots.txt

- Applebot follows standard robots.txt directives aimed at `Applebot`.
- **If there is no `Applebot` group but there is a `Googlebot` group, Applebot follows the Googlebot group.**
- Applebot does **not** support `Crawl-delay`; it slows down by itself when a site gets slow or returns errors.
- `Applebot-Extended` does not crawl. Disallowing it only stops use of Applebot-crawled data for training
  Apple's foundation models. Pages stay in Apple search, and Apple says Applebot-Extended rules are **not
  considered in ranking**.

## Rendering

Applebot may render pages in a browser. Do not block CSS, JS or XHR endpoints needed to render the page in
robots.txt, or make the page degrade gracefully without them.

## Indexing controls

- Meta robots in `<head>` (`name="robots"` or `name="applebot"`) and the `X-Robots-Tag` header
  (e.g. `X-Robots-Tag: applebot: nosnippet`) are supported.
- `noindex`: not indexed, not in Spotlight or Siri Suggestions.
- `nosnippet`: no description or web answer; suggestions show only the title; the content is **not used as
  context for AI-generated output** in Apple products. This is Apple's opt-out for AI answers.
- `nofollow`, `none`, `all` as usual.
- Paywalled pages: page-level JSON-LD `"isAccessibleForFree": false` keeps them eligible for search, but
  Apple then does not use the content as context for AI output (section-level `hasPart` is not supported).

## Ranking factors Apple lists for Apple Search

Apple may take into account, with no predetermined weighting:

- aggregated user engagement with search results,
- relevance of the page topic and content to the search terms,
- number and quality of links from other pages,
- approximate user location signals,
- webpage design characteristics.

In practice the same work as for Google helps: relevant content, good links, a usable page design.

## Local businesses and brands

Apple Business (formerly Apple Business Connect, now merged with Apple Business Manager and Essentials)
lets a business manage its place card on Apple Maps and its brand presence in Apple apps. Keep the data
consistent with the website and Google Business Profile.

## Typical choices

| Goal | Setting |
|---|---|
| Appear in Spotlight, Siri, Safari | allow `Applebot` (also via a Googlebot group if no Applebot group exists) |
| No training of Apple models | `User-agent: Applebot-Extended` + `Disallow: /` (no effect on search) |
| No use in Apple AI answers for some content | `nosnippet` (meta `applebot` or `robots`, or `X-Robots-Tag: applebot: nosnippet`) |
| Paywall | `isAccessibleForFree: false` in page-level JSON-LD |
