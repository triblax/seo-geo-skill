# AI search optimization (GEO / AEO)

GEO = Generative Engine Optimization, AEO = Answer Engine Optimization: being found, quoted and
linked in AI answers (Google AI Overviews and AI Mode, Bing Copilot, ChatGPT search, Perplexity, Claude,
Seznam AI answers).

## What the engines say

- **Google**: its generative AI features are rooted in the core Search ranking and quality systems and
  select supporting links from the Search index (retrieval-augmented generation). Foundational SEO
  applies. You do **not** need llms.txt or other AI files, special markup, Markdown copies, "chunking",
  rewriting for AI, or inauthentic mentions. Structured data is not required for AI features.
- **Bing**: Bing, Copilot and grounding API results use the same crawling, indexing and ranking
  foundation; SEO best practices support eligibility for AI answers and citations. IndexNow and accurate
  sitemap `lastmod` keep Copilot answers from citing outdated URLs.
- **Seznam**: generates AI answers from web content, cites sources, and respects robots.txt opt-outs.

## Eligibility switches

- **Google Search Console > Settings > Search generative AI**: "Include" (default) or "Exclude" your
  property from AI Overviews, AI Mode and generative AI features in Discover. Child properties inherit the
  setting from the closest parent that changed it. Check it when a site never appears in AI features.
- A page must be indexed and eligible for a snippet. `nosnippet`, `max-snippet:0` or `data-nosnippet` on the
  main text limit or prevent use in AI features (and in Bing Copilot citations).
- **Seznam**: opt out of AI answers with any of `User-agent: Seznam-Extended`, `User-agent: AI` or
  `User-agent: MachineLearning` + `Disallow: /` in robots.txt; `<meta name="seznambot" content="nosnippet">`
  also disables normal snippets.

## AI crawlers by purpose (official operator documentation)

| Operator | Search / citations | Training | User-triggered fetch |
|---|---|---|---|
| Google | `Googlebot` (Search incl. AI Overviews, AI Mode) | `Google-Extended` (robots token only; see below) | user-triggered fetchers (see Google's crawler list) |
| Microsoft | `bingbot` (Bing, Copilot) | - | - |
| OpenAI | `OAI-SearchBot` (ChatGPT search answers) | `GPTBot` | `ChatGPT-User` (robots.txt "may not apply"; not used for search inclusion) |
| Anthropic | `Claude-SearchBot` (indexing for search results) | `ClaudeBot` | `Claude-User` (honors robots.txt; blocking it "may reduce visibility for user-directed web search") |
| Perplexity | `PerplexityBot` (search results; not for training) | - | `Perplexity-User` (links the page in answers; "generally ignores robots.txt") |
| Seznam | `SeznamBot`; `Seznam-Extended` / `AI` / `MachineLearning` = opt-out of AI answers (not a training token) | - | - |
| Apple | `Applebot` (Spotlight, Siri, Safari) | `Applebot-Extended` (robots token: opt out of training Apple foundation models) | - |

Notes:

- `Google-Extended` limits training **and grounding in Google's non-Search generative AI products**
  (e.g. the Gemini app). It has no effect on Google Search, AI Overviews or AI Mode.
- If robots.txt has no group for Applebot but has one for Googlebot, Applebot follows the Googlebot group.
- User-triggered fetchers read a page when a person asks the assistant about it. Blocking them
  (robots.txt or WAF) means the assistant cannot read or link that page for that user. Allow them if you
  want AI visibility.
- Anthropic also documents a "no AI training" preference signal (IETF aipref); see its crawler page.

Each token is independent. Example for a publisher who wants AI search visibility but no model training
(search bots are allowed by default, so they need no group; a named group would **replace** the `*`
group for that bot, including its Disallow rules):

```text
User-agent: *
Disallow: /admin/

# model training: not allowed
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Applebot-Extended
Disallow: /

# also limits grounding in non-Search Google AI products (e.g. Gemini app); no effect on Google Search
User-agent: Google-Extended
Disallow: /
```

What blocking a search bot does, per operator: blocking `OAI-SearchBot` keeps the site out of ChatGPT
search answers (it can still appear as a navigational link; changes take about 24 hours); blocking
`Claude-SearchBot` "may reduce" visibility in Claude search. Blocking only training bots does not affect
these search features.

robots.txt is a request; enforcement needs a WAF that verifies bots by IP. Google, Bing, OpenAI, Anthropic,
Perplexity and Apple publish IP lists or verification methods. Make sure the WAF policy matches robots.txt,
otherwise allowed bots get 403/429 anyway, and never block `/robots.txt` itself in the WAF (Anthropic notes
that blocking its IPs prevents it from reading your robots.txt).

## Content that is easy to cite

**Documented by Bing** for search and grounding (Bing Webmaster Guidelines, content sections):

- Address the main topic early; avoid long introductions before the answer.
- Focus each URL on a single topic.
- Avoid ambiguous references: name the entity instead of "it" or "this", so a quoted passage still makes
  sense on its own.
- Keep content fresh and accurate; outdated pages lead to outdated citations.

**Heuristics** (consistent with Google's "organize content to help readers", not documented ranking rules;
do not oversell them):

- Start a section with a direct, self-contained answer or definition
  ("Asthma is a chronic inflammation of the airways..."), then details.
- Descriptive headings, often phrased like the question people ask.
- Concrete facts with sources, numbers with units and dates; comparison tables as real HTML `<table>`.
- Original value: data, experience, tools, calculators, local knowledge. Summaries of what is everywhere
  else are rarely the cited source.
- Make the brand and site name consistent (title, `WebSite` name, `Organization`), so answers can name you.

## Shops and local businesses

Google's AI guide: product listings and local business details in AI answers come from Merchant Center
(product feeds) and Google Business Profile. Keep them complete and in sync with the website.

## Measuring

- Google Search Console: performance data for AI Overviews / AI Mode, Insights query groups, impression
  share for AI responses.
- Bing Webmaster Tools: search performance, crawl and index status.
- Analytics and server logs: referrals from chatgpt.com, perplexity.ai, copilot.microsoft.com,
  claude.ai, gemini.google.com; crawler hits per user agent (verify IPs).
