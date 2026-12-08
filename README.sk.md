# SEO + GEO skill pre Claude (a iných AI agentov)

[English](README.md) | **Slovensky**

Bezplatný **skill** s otvoreným kódom, ktorý naučí Clauda, ako urobiť web ľahko nájditeľný vo
vyhľadávačoch **Google, Bing a Seznam** aj v **odpovediach AI** (Google AI Overviews a AI Mode, Bing Copilot, Apple Siri a Spotlight,
vyhľadávanie ChatGPT, Perplexity, Claude).

Čím sa líši: pravidlá vychádzajú z **oficiálnej dokumentácie** Google, Bingu, Seznamu, OpenAI, Anthropicu,
Perplexity a Apple (odkazy v [`sources.md`](skills/seo-geo/references/sources.md), naposledy overené
8. 12. 2026) a všetko ostatné je jasne označené ako heuristika. Populárne rady, ktoré sú nepravdivé alebo
nepreukázané (llms.txt, „chunking“, rozšírené výsledky FAQ, vymyslené „GEO skóre“), sú zvlášť v
[`myths.md`](skills/seo-geo/references/myths.md), aby ich agent neopakoval.

> Neoficiálny projekt. Nie je spojený so spoločnosťami Anthropic, Google, Microsoft, Seznam.cz, OpenAI,
> Perplexity ani Apple a tie ho nepodporujú.

## Ste začiatočník? Začnite tu

- **SEO** (optimalizácia pre vyhľadávače) = aby vyhľadávače vaše stránky ľahko našli, pochopili a
  zobrazili. Väčšina je zdravý rozum: užitočný obsah, jasné nadpisy, fungujúce odkazy, rýchla stránka.
- **GEO** (optimalizácia pre generatívne vyhľadávače, nazýva sa aj AEO) = aby vás AI citovala a odkazovala
  na vás, keď sa jej ľudia pýtajú. Dobrá správa: Google aj Bing uvádzajú, že odpovede AI stoja na rovnakých
  základoch ako bežné vyhľadávanie. Dobré SEO **je** dobré GEO. Netreba tajné súbory ani triky.
- **Skill** je priečinok s inštrukciami (`SKILL.md`), ktoré si Claude prečíta, keď ich úloha potrebuje.
  Pravidlá si nemusíte pamätať, stačí sa Clauda opýtať, napríklad *„Je moja stránka v poriadku pre SEO?“*.

Samotné inštrukcie skillu sú po anglicky. Claude vám však odpovedá v jazyku, v ktorom sa ho pýtate.

## Inštalácia

### Claude Code

Skopírujte priečinok `skills/seo-geo` do priečinka so skillmi:

```bash
# pre všetky projekty (osobný skill)
git clone https://github.com/triblax/seo-geo-skill.git seo-geo-skill
mkdir -p ~/.claude/skills
cp -r seo-geo-skill/skills/seo-geo ~/.claude/skills/

# alebo len pre jeden projekt
mkdir -p vas-projekt/.claude/skills
cp -r seo-geo-skill/skills/seo-geo vas-projekt/.claude/skills/
```

V systéme Windows (PowerShell):

```powershell
git clone https://github.com/triblax/seo-geo-skill.git seo-geo-skill
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse seo-geo-skill\skills\seo-geo "$HOME\.claude\skills\"

# alebo len pre jeden projekt
New-Item -ItemType Directory -Force "vas-projekt\.claude\skills" | Out-Null
Copy-Item -Recurse seo-geo-skill\skills\seo-geo "vas-projekt\.claude\skills\"
```

Spustite novú session Claude Code. Skill sa načíta sám, keď sa úloha týka SEO alebo AI vyhľadávania;
zavolať ho môžete aj priamo príkazom `/seo-geo`. Či je nainštalovaný, overíte otázkou
*„Aké skilly máš k dispozícii?“*.

**Aktualizácia** na novšiu verziu: v naklonovanom priečinku spustite `git pull` a priečinok skopírujte
znova (v PowerShelli pridajte k `Copy-Item` prepínač `-Force`).

### Aplikácie Claude (claude.ai, desktop)

Zabaľte priečinok `seo-geo` do ZIP (v ZIP musí byť priečinok a v ňom `SKILL.md`) a nahrajte ho ako vlastný
skill v nastaveniach aplikácie. Aktuálne umiestnenie v menu a požiadavky nájdete v pomocníkovi Anthropicu.

### Iní AI agenti

`SKILL.md` a priečinok `references` sú obyčajný Markdown. Agenti, ktorí podporujú formát `SKILL.md`
(alebo ktorým viete nastaviť priečinok s inštrukciami), ich môžu použiť bez úprav.

## Čo sa môžete opýtať

- „Skontroluj https://example.com/stranka z pohľadu SEO a AI vyhľadávania a napíš 3 najdôležitejšie opravy.“
- „Napíš titulok, meta popis a JSON-LD pre tento článok.“
- „Ktoré AI roboty mám povoliť v robots.txt, ak chcem byť v ChatGPT a Perplexity, ale nechcem, aby sa
  na mne trénovali modely?“
- „Oplatí sa llms.txt?“ / „Potrebujem ešte FAQ schému?“
- „Sprav mi kontrolný zoznam pred spustením novej stránky.“
- „Moja stránka nie je v indexe, čo mám skontrolovať najskôr?“

## Čo je vnútri

| Súbor | Téma |
|---|---|
| [`SKILL.md`](skills/seo-geo/SKILL.md) | postup, kľúčové pravidlá, čo nikdy nerobiť |
| [`technical.md`](skills/seo-geo/references/technical.md) | prehľadávanie, robots.txt, canonical, sitemap, cache s ETag, JavaScript, Core Web Vitals, firewall a roboty |
| [`on-page.md`](skills/seo-geo/references/on-page.md) | titulky, popisy, nadpisy, obsah, interné odkazy, rozcestníky |
| [`structured-data.md`](skills/seo-geo/references/structured-data.md) | JSON-LD, ktoré má stále zmysel, zrušené typy, dátumy |
| [`eeat-ymyl.md`](skills/seo-geo/references/eeat-ymyl.md) | dôveryhodnosť, zdravie a peniaze, obsah tvorený AI |
| [`ai-search-geo.md`](skills/seo-geo/references/ai-search-geo.md) | AI Overviews, Copilot, ChatGPT, Perplexity, Claude; tabuľka AI robotov |
| [`bing-seznam-indexnow.md`](skills/seo-geo/references/bing-seznam-indexnow.md) | Bing, Seznam, IndexNow |
| [`apple.md`](skills/seo-geo/references/apple.md) | Apple: Siri, Spotlight, Safari, Apple Intelligence, Applebot |
| [`myths.md`](skills/seo-geo/references/myths.md) | rady, ktoré sú nepravdivé, zastarané alebo nepreukázané |
| [`checklist.md`](skills/seo-geo/references/checklist.md) | kontrolný zoznam pred spustením a pri kontrole |
| [`sources.md`](skills/seo-geo/references/sources.md) | oficiálne zdroje |

## Obmedzenia

- Vyhľadávače sa menia. Pravidlá majú dátum overenia, tie dôležité si občas preverte.
- Skill pomáha agentovi uvažovať a kontrolovať. Nenahrádza Search Console, Bing Webmaster Tools ani
  skutočné meranie.
- Pozíciu vo vyhľadávaní nezaručí nikto, ani tento skill.

## Ako prispieť

Opravy sú vítané, najmä s odkazom na **oficiálny** zdroj. Prosím, neposielajte taktiky podložené len
štúdiami tretích strán, tie patria nanajvýš do `myths.md` ako „nepreukázané“.

## Ďalšie bezplatné nástroje od autora

Autorom skillu je **Juraj Petrík (triblax)**, PHP vývojár a analytik. Ak potrebujete pomôcť s analýzou,
vývojom alebo optimalizáciou webovej aplikácie, pozrite si **[triblax.zaujimave.info](https://triblax.zaujimave.info/)**.

Ak vám skill pomohol, pozrite si aj ďalšie bezplatné projekty od rovnakého autora:

- **[tools.0x007.vip](https://tools.0x007.vip/)** – bezplatné nástroje pre Windows: rýchle hľadanie súborov
  (fastfind), najväčšie súbory a priečinky na disku (findbiggest), aplikácie pre OpenRouter a Ollama Cloud.
- **[biorytmus.zaujimave.info](https://biorytmus.zaujimave.info/)** – kalkulačka biorytmov, znamenia
  zverokruhu, čínsky horoskop, numerológia a lunárny kalendár.
- **[ham-ham.vip](https://ham-ham.vip/)** – chutné recepty a jedálniček na raňajky, obed, večeru aj
  dezerty, s uvedenými alergénmi.

## Licencia

[MIT](LICENSE)
