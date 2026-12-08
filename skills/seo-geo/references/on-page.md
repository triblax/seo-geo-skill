# On-page SEO

## Title (`<title>`)

- Unique per page, describes the page content, in the same language and script as the page.
- No length limit in Google; it truncates to the device width. Heuristic: put the important words in the
  first ~50-60 characters.
- Brand at the start or end with a separator (`Topic – Brand`), not repeated keyword lists.
- Google may rewrite the title link if the title is generic, stuffed, outdated or does not match the
  page; a clear H1 that matches the title helps.

## Meta description

- Unique, a short summary or answer that makes people click; can be a full sentence or two.
- No fixed limit; Google may use page text instead. Heuristic: ~120-155 characters avoids truncation.
- Google may use it for the snippet; it affects clicks. Bing: missing, duplicate or overly short titles and
  meta descriptions may reduce indexing reliability and ranking. Seznam also uses it for result snippets.

## Headings and structure

- One clear main heading (a single H1 is a safe convention, not a Google rule); H2 for sections, H3 inside
  them. Bing asks for a logical H1-H6 hierarchy.
- Organize text in sections with headings and short paragraphs; that is what Google's AI guide calls
  "organize content in a way that helps your readers". No ideal page length exists.
- Put the main content first; make it easy to tell main content from navigation and ads.

## Content

- Write for people. Original information, first-hand experience, clear answers. Commodity content
  (common knowledge available everywhere) is less likely to stand out, in classic and AI search.
- Keep important facts accurate and updated; date real updates visibly ("Last updated: ...").
- Avoid creating many pages for each keyword variant; Google understands synonyms.
- Images and video help (classic, image, video and AI results). Descriptive file names and `alt`
  text, `width`/`height` attributes, modern formats (WebP/AVIF).

## Internal linking

- Every important page reachable within a few clicks from the home page; no orphan pages.
- Descriptive anchor text ("calculate your net wage"), not "click here" (Google link best practices).
  Vary anchors naturally (heuristic).
- Links in the main content carry more context than footer/nav links (heuristic).
- Do not use `nofollow` on your own internal links; it only stops link discovery (heuristic).
- Breadcrumbs: visible breadcrumb plus `BreadcrumbList` JSON-LD with the same items.

### Hub (pillar) and detail pages

A hub page that lists many detail pages (e.g. "Diseases A-Z" linking to 130 articles):

- The hub links to every detail page with the detail page's real name as anchor.
- Each detail page links back to the hub in its body ("More diseases A-Z"), and ideally to 2-3
  related detail pages (heuristic: links both ways help discovery and show the topic structure).
- Give the hub its own unique text: a short intro per section that explains the topic, not only a list
  of links. Excerpts copied from the detail pages are fine as card snippets but are not unique content.
- Server-render all links; a client-side search box may filter them but must not be the only way to reach them.
- Update the hub when detail pages are added (regenerate from the source of truth, not by hand).
- Linking across your own subdomains works like linking across sites: normal links, no nofollow.

## URLs

- Readable words separated by hyphens, no session IDs (Google URL structure guidance). Lowercase and
  transliterated diacritics avoid encoding and duplicate-URL problems (heuristic).
- Keep URLs stable; when a URL must change, 301-redirect the old one and update internal links.
