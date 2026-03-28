# Google Play ASO Rules Reference

Rules enforced by the gpc-aso-audit skill. Each rule links to the check that tests it.

## Indexing Rules

- **Title, short description, AND full description are ALL indexed** for Google Play search. This is the biggest difference from Apple: description content directly affects search rankings.
- **Developer name is indexed** and contributes to keyword matching.
- **Package name is partially indexed** — words in the package name may contribute to search relevance.
- **Google Play uses semantic understanding** — it recognizes synonyms, related terms, and intent. Keyword stuffing is penalized, natural language is rewarded.
- **Keyword density in description matters** — aim for 2-5% density for primary keywords (2-5 occurrences per 1000 characters). Over-repetition triggers spam filters.
- **First 1-2 sentences of full description carry extra weight** — Google treats the opening as a summary. Front-load primary keywords here.

## Title Rules

- **30-character limit** (reduced from 50 in 2021).
- **Include primary keyword** — the title is the strongest ranking signal.
- **Brand name + primary keyword** is the ideal pattern: "AppName: Primary Keyword".
- **Do not use ALL CAPS** — violates Google Play policy and risks suspension.
- **Do not use emoji in title** — policy violation.
- **Do not use "free", "best", "#1"** — misleading metadata, policy violation.

## Short Description Rules

- **80-character limit.**
- **Second strongest indexing field** after title.
- **Include 2-3 secondary keywords** naturally.
- **Cover both problem and solution keywords** -- e.g., for a sobriety app, include both "sobriety" (solution) AND "alcohol" (problem) terms. Users search using both problem-language and solution-language.
- **Call to action works well** -- "Track your workouts, plan meals, and reach your fitness goals."
- **Every word counts** -- no filler. Repeating title keywords is acceptable on Google Play (unlike Apple) since cross-field presence reinforces relevance.

## Full Description Rules

- **4,000-character limit.**
- **Indexed for search** — unlike Apple, description keywords directly affect discoverability.
- **First 167 characters visible before "Read more"** — this is your conversion hook.
- **Keyword density guidelines:**
  - Primary keyword: 3-5 times across full description
  - Secondary keywords: 2-3 times each
  - Long-tail phrases: 1-2 times each
  - Total keyword density should not exceed 4-5% — Google penalizes stuffing
- **Use natural language** — Google's NLP detects and penalizes unnatural keyword placement.
- **Structure with line breaks** — Google Play renders line breaks. Use short paragraphs.
- **Do not use HTML** — Google Play strips it; use Unicode formatting sparingly (bullets: *, dashes).
- **Feature lists improve conversion** — bullet-point key features in the middle section.

## Character Limits

| Field | Limit |
|-------|-------|
| Title | 30 |
| Short description | 80 |
| Full description | 4,000 |
| Changelogs (What's New) | 500 |

**IMPORTANT: Character counting gotcha.** Google Play counts characters differently from Unix `wc -m`. Accented characters (á, ã, ç, é, ô, ü, etc.) may count as more than 1 character internally. For accented-heavy languages (pt-BR, fr-FR, de-DE, es-ES), keep descriptions under ~3,900 by `wc -m` to leave a safety buffer. CJK and English are less affected.

## Localization Rules

- **Localize per market** — do not just translate. Research what users in each locale actually search for.
- **Google Play supports 77+ locales** — more than Apple. Covering more locales = more discoverability.
- **Default locale acts as fallback** for unlocalized stores.
- **Identical descriptions across locales** indicates untranslated metadata.
- **Changelogs should be localized** — they appear prominently on the store listing.
- **Right-to-left (RTL) locales** (Arabic, Hebrew, Farsi, Urdu): verify text renders correctly and keywords are in the correct script.

## Google Play-Specific Ranking Factors

- **Install velocity** — download rate relative to category peers.
- **Uninstall rate** — high uninstalls hurt rankings.
- **Ratings and review volume** — both quantity and recency matter.
- **Crash rate and ANRs** — technical quality signals from Android Vitals.
- **Update frequency** — regularly updated apps rank higher.
- **Content freshness** — recently updated descriptions may get a boost.

## Policy Violations to Avoid

- Keyword stuffing (repeating terms unnaturally).
- Misleading metadata ("best", "free", "#1", "top").
- ALL CAPS in title or description.
- Emoji in title.
- Irrelevant keywords (targeting unrelated searches).
- Repetitive text (same sentence repeated for keyword density).
- Excessive formatting (Unicode symbols used as decoration).

## Fastlane Metadata File Layout

```
fastlane/metadata/android/
  {locale}/
    title.txt              (30 chars)
    short_description.txt  (80 chars)
    full_description.txt   (4,000 chars)
    video.txt              (YouTube URL, optional)
    changelogs/
      {version_code}.txt   (500 chars)
    images/
      phoneScreenshots/
      sevenInchScreenshots/
      tenInchScreenshots/
      tvScreenshots/
      wearScreenshots/
      icon.png
      featureGraphic.png
      promoGraphic.png
      tvBanner.png
```

## Locale Codes (Google Play)

Google Play uses IETF BCP 47 locale codes. Common ones:
- `en-US`, `en-GB`, `en-AU`, `en-IN`
- `es-ES`, `es-419` (Latin America)
- `pt-BR`, `pt-PT`
- `zh-CN`, `zh-TW`
- `fr-FR`, `fr-CA`
- `de-DE`, `it-IT`, `ja-JP`, `ko-KR`
- `ar`, `he`, `hi-IN`, `ru-RU`, `tr-TR`
- `id`, `ms`, `th`, `vi`, `uk`
- `pl-PL`, `nl-NL`, `sv-SE`, `da-DK`, `nb-NO`, `fi-FI`
