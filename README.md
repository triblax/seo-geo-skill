# SEO + GEO skill for Claude (and other AI agents)

**English** | [Slovensky](README.sk.md)

A free, open-source **skill** that teaches Claude how to make websites easy to find in **Google, Bing,
Seznam** and in **AI answers** (Google AI Overviews and AI Mode, Bing Copilot, Apple Siri and Spotlight,
ChatGPT search, Perplexity, Claude).

What makes it different: the rules come from the **official documentation** of Google, Bing, Seznam,
OpenAI, Anthropic, Perplexity and Apple (links in [`sources.md`](skills/seo-geo/references/sources.md),
last verified 2026-12-08), and everything else is clearly labelled as a heuristic. Popular advice that is
wrong or unproven (llms.txt, "chunking", FAQ rich results, invented "GEO scores") is listed separately in
[`myths.md`](skills/seo-geo/references/myths.md), so the agent does not repeat it.

> Unofficial project. Not affiliated with or endorsed by Anthropic, Google, Microsoft, Seznam.cz, OpenAI,
> Perplexity or Apple.

## New to this? Start here

- **SEO** (Search Engine Optimization) = making your pages easy for search engines to find, understand
  and show. Most of it is common sense: useful content, clear titles, working links, a fast page.
- **GEO** (Generative Engine Optimization, also AEO) = being quoted and linked when people ask an AI.
  The good news: Google and Bing both say AI answers are built on the same foundations as normal search.
  Good SEO **is** good GEO. You do not need secret files or tricks.
- A **skill** is a folder with instructions (`SKILL.md`) that Claude reads when a task needs it. You do
  not have to remember any of the rules; you just ask Claude, for example *"Is my page SEO friendly?"*.

## Install

### Claude Code

Copy the `skills/seo-geo` folder into your skills folder:

```bash
# all your projects (personal skill)
git clone https://github.com/triblax/seo-geo-skill.git seo-geo-skill
mkdir -p ~/.claude/skills
cp -r seo-geo-skill/skills/seo-geo ~/.claude/skills/

# or only one project
mkdir -p your-project/.claude/skills
cp -r seo-geo-skill/skills/seo-geo your-project/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/triblax/seo-geo-skill.git seo-geo-skill
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse seo-geo-skill\skills\seo-geo "$HOME\.claude\skills\"

# or only one project
New-Item -ItemType Directory -Force "your-project\.claude\skills" | Out-Null
Copy-Item -Recurse seo-geo-skill\skills\seo-geo "your-project\.claude\skills\"
```

Start a new Claude Code session. The skill loads automatically when a task is about SEO or AI search;
you can also call it directly with `/seo-geo`. To check that it is installed, ask Claude
*"What skills are available?"*.

**Update** to a newer version: `git pull` in the cloned folder, then copy the folder again (in PowerShell
add `-Force` to `Copy-Item`).

### Claude apps (claude.ai, desktop)

Zip the `seo-geo` folder (the ZIP must contain the folder with `SKILL.md` inside) and upload it as a
custom skill in the app settings. See Anthropic's help pages for the current menu location and
requirements.

### Other AI agents

`SKILL.md` and the `references` folder are plain Markdown. Agents that support the `SKILL.md` format
(or that you can point to a folder of instructions) can use them as they are.

## What you can ask

- "Review https://example.com/page for SEO and AI search and tell me the 3 most important fixes."
- "Write the title, meta description and JSON-LD for this article."
- "Which AI bots should I allow in robots.txt if I want to appear in ChatGPT and Perplexity, but not be
  used for training?"
- "Is llms.txt worth it?" / "Do I still need FAQ schema?"
- "Make a launch checklist for my new page."
- "My page is not indexed, what should I check first?"

## What is inside

| File | Topic |
|---|---|
| [`SKILL.md`](skills/seo-geo/SKILL.md) | workflow, key rules, what never to do |
| [`technical.md`](skills/seo-geo/references/technical.md) | crawling, robots.txt, canonical, sitemaps, ETag caching, JavaScript, Core Web Vitals, firewalls vs. crawlers |
| [`on-page.md`](skills/seo-geo/references/on-page.md) | titles, descriptions, headings, content, internal links, hub pages |
| [`structured-data.md`](skills/seo-geo/references/structured-data.md) | JSON-LD that still matters, deprecated types, dates |
| [`eeat-ymyl.md`](skills/seo-geo/references/eeat-ymyl.md) | trust, health and money topics, AI-generated content |
| [`ai-search-geo.md`](skills/seo-geo/references/ai-search-geo.md) | AI Overviews, Copilot, ChatGPT, Perplexity, Claude; AI crawler table |
| [`bing-seznam-indexnow.md`](skills/seo-geo/references/bing-seznam-indexnow.md) | Bing, Seznam (Czech market), IndexNow |
| [`apple.md`](skills/seo-geo/references/apple.md) | Apple: Siri, Spotlight, Safari, Apple Intelligence, Applebot |
| [`myths.md`](skills/seo-geo/references/myths.md) | advice that is wrong, outdated or unproven |
| [`checklist.md`](skills/seo-geo/references/checklist.md) | launch / review checklist |
| [`sources.md`](skills/seo-geo/references/sources.md) | official sources |

## Limits

- Search engines change. Rules carry a verification date; re-check important ones.
- The skill helps an agent reason and review. It does not replace Search Console, Bing Webmaster Tools
  or real measurement.
- No ranking is guaranteed by anyone, including this skill.

## Contributing

Corrections are welcome, especially with a link to an **official** source. Please do not send tactics
that are only supported by third-party studies; those go to `myths.md` as "unproven", if anywhere.

## More free tools from the author

The skill is made by **Juraj Petrík (triblax)**, a PHP developer and analyst. If you need help with the
analysis, development or optimization of a web application, see **[triblax.zaujimave.info](https://triblax.zaujimave.info/en/)**.

If this skill helped you, have a look at other free projects by the same author:

- **[tools.0x007.vip](https://tools.0x007.vip/)** – free Windows tools: fast file search (fastfind), finding
  the biggest files and folders on a disk (findbiggest), desktop clients for OpenRouter and Ollama Cloud.
- **[biorytmus.zaujimave.info](https://biorytmus.zaujimave.info/)** – biorhythm calculator, zodiac signs,
  Chinese horoscope, numerology and a lunar calendar (Slovak).
- **[ham-ham.vip](https://ham-ham.vip/)** – tasty recipes and meal plans for breakfast, lunch, dinner and
  desserts, with allergens listed (Slovak).

## License

[MIT](LICENSE)
