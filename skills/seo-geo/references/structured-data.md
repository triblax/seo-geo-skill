# Structured data (schema.org, JSON-LD)

## Principles

- Google: structured data is **not required** for AI features and there is no special AI schema. It is
  still worth using where it makes a page eligible for rich results or describes entities clearly.
- Prefer JSON-LD in a `<script type="application/ld+json">` in the server HTML.
- Mark up only what is visible on the page; markup must match the content (Google structured data
  policies). Misleading markup can lead to a manual action.
- Use absolute URLs. One `@context` at the top; with `@graph` the nodes share it and can reference each
  other by `@id` (e.g. `"breadcrumb": {"@id": "https://example.com/page/#breadcrumb"}`).
- Validate with Google's Rich Results Test and the Schema Markup Validator. Tools that only fetch raw
  HTML (curl) do not see JSON-LD injected by JavaScript.

## What still produces visible results (Google, December 2026)

Check the current list in Google's "Structured data markup that Google Search supports" gallery before
relying on a type. Commonly useful:

| Page | Types |
|---|---|
| Article, blog, news | `Article` / `NewsArticle` / `BlogPosting` with `headline`, `image`, `datePublished`, `dateModified`, `author` |
| Any page in a hierarchy | `BreadcrumbList` |
| Product / shop | `Product`, `Offer`, `AggregateRating`, `Review`, merchant listing fields |
| Recipe | `Recipe` (also shown by Seznam) |
| Local business | `LocalBusiness` (+ Google Business Profile) |
| Event, job, course, video, software app, dataset | their specific types |
| Site name | `WebSite` with `name` on the home page |
| Organization logo | `Organization` with `logo`, `url`, `sameAs` |

## Deprecated or limited (do not add for Google)

- **FAQPage**: FAQ rich results no longer appear in Google Search since **2026-05-07**.
  Seznam still shows FAQ snippets from FAQPage, so it can stay on genuine Q&A content for Czech traffic.
  Never add FAQ markup for content that is not a visible FAQ. Do not remove existing valid FAQPage or
  HowTo markup just because Google stopped showing it: it is harmless and still used by Seznam.
- **HowTo**: no Google rich result since 2023. Seznam still shows how-to snippets.
- **Speakable**: only for news content read aloud by Google Assistant; not a general AI signal.
- Markup that has no Google feature (e.g. `MedicalWebPage`, `CollectionPage`, `ItemList` outside
  carousels) is harmless and can help machines understand the page, but expect no visible effect.

## Dates

- Show a visible date ("Published", "Last updated") and put the same values in `datePublished` /
  `dateModified` (time and timezone optional, must not contradict the visible date).
- Dates describe the page, not the event in it; no future dates.
- Change `dateModified` only after a substantial content change, never on redeploy or typo fixes.

## Patterns

Hub / list page:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "CollectionPage",
      "@id": "https://example.com/diseases/",
      "url": "https://example.com/diseases/",
      "name": "Diseases A-Z",
      "inLanguage": "en",
      "datePublished": "2026-12-08",
      "dateModified": "2026-12-08",
      "breadcrumb": {"@id": "https://example.com/diseases/#breadcrumb"},
      "mainEntity": {
        "@type": "ItemList",
        "numberOfItems": 2,
        "itemListElement": [
          {"@type": "ListItem", "position": 1, "url": "https://example.com/diseases/flu", "name": "Flu"},
          {"@type": "ListItem", "position": 2, "url": "https://example.com/diseases/asthma", "name": "Asthma"}
        ]
      }
    },
    {
      "@type": "BreadcrumbList",
      "@id": "https://example.com/diseases/#breadcrumb",
      "itemListElement": [
        {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/"},
        {"@type": "ListItem", "position": 2, "name": "Diseases A-Z", "item": "https://example.com/diseases/"}
      ]
    }
  ]
}
```

Article with author (the author page should exist and describe the person or team):

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "What is asthma",
  "datePublished": "2026-11-02",
  "dateModified": "2026-12-01",
  "author": {"@type": "Person", "name": "Jane Doe", "url": "https://example.com/authors/jane-doe"},
  "image": ["https://example.com/img/asthma-1200.jpg"]
}
```
