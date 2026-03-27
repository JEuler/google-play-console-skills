---
name: gpc-localize-metadata
description: Translate and localize Google Play metadata (title, short description, full description, changelogs) across multiple locales using LLM translation. Works with fastlane metadata format.
---

# Google Play Metadata Localization

Translate Google Play metadata from a source locale to target locales, respecting character limits and ASO best practices.

## Key Difference from Apple Localization

On Google Play, the full description is indexed for search. Translations must not just be accurate, they must include **locally relevant keywords** in the target market's language. A direct translation often misses search terms that local users actually type.

## Preconditions

- Source metadata exists in fastlane format: `fastlane/metadata/android/{source-locale}/`
- Target locale directories will be created if they don't exist.

## Workflow

### Step 1: Identify Source and Targets

Ask the user:
1. Source locale (default: `en-US`)
2. Target locales (specific list, or "all" for common Google Play locales)
3. Metadata path (default: `fastlane/metadata/android`)

If "all" targets, use these high-value locales:
`de-DE`, `es-ES`, `es-419`, `fr-FR`, `it-IT`, `ja-JP`, `ko-KR`, `pt-BR`, `ru-RU`, `zh-CN`, `zh-TW`, `ar`, `hi-IN`, `tr-TR`, `nl-NL`, `pl-PL`, `sv-SE`, `id`, `th`, `vi`

### Step 2: Read Source Metadata

Read all files from the source locale:
- `title.txt` (30 chars)
- `short_description.txt` (80 chars)
- `full_description.txt` (4,000 chars)
- Latest `changelogs/{version_code}.txt` (500 chars)

### Step 3: Translate Each Locale

For each target locale, translate all fields following these rules:

#### Title (30 chars)

- Translate the descriptive portion; keep the app name in Latin script unless the market strongly prefers localized names (CJK, Arabic, Cyrillic markets).
- **Must fit within 30 characters.** If the translation is too long, shorten the descriptive part, not the app name.
- Include the primary keyword for that market if possible.

#### Short Description (80 chars)

- Translate with emphasis on keywords local users search for.
- **Do not just translate word-for-word.** Adapt the call-to-action for cultural relevance.
- Must fit within 80 characters.
- Include 2-3 keywords that local users would actually search for.

#### Full Description (4,000 chars)

- **This is the most important field for Google Play ASO.** Google indexes every word.
- Translate naturally, but ensure key search terms in the target language appear 3-5 times.
- Maintain the same structure (paragraphs, bullet points, features list) as the source.
- The first 167 characters must be compelling and contain primary keywords (visible before "Read more").
- Do not keyword-stuff. Google's NLP detects unnatural language.
- Adapt cultural references, units of measurement, and examples for the target market.

#### Changelogs (500 chars)

- Brief, direct translation.
- Keep technical terms (API, bug fix, etc.) in English if commonly understood in the target market.
- Must fit within 500 characters.

### Step 4: Character Limit Validation

After translating, verify every field fits its limit:

| Field | Limit |
|-------|-------|
| title.txt | 30 |
| short_description.txt | 80 |
| full_description.txt | 4,000 |
| changelogs/*.txt | 500 |

If a translation exceeds the limit:
1. Identify the overflow amount
2. Shorten by removing filler words, restructuring sentences, or using shorter synonyms
3. **Never truncate mid-word or mid-sentence**
4. Re-verify after shortening

### Step 5: Write Files

For each target locale:

```bash
mkdir -p fastlane/metadata/android/{locale}/changelogs
```

Write each translated field to its file. Use the Write tool, not echo, to avoid encoding issues.

**Important:** Write files without trailing newlines. The content should be exactly the translated text.

### Step 6: Report

After all locales are done, output a summary:

```
### Localization Report

| Locale | Title | Short Desc | Full Desc | Changelog | Status |
|--------|-------|------------|-----------|-----------|--------|
| de-DE  | 29/30 | 78/80     | 3400/4000 | 180/500   | OK     |
| ja-JP  | 22/30 | 74/80     | 3800/4000 | 200/500   | OK     |
| ar     | 28/30 | 80/80     | 3600/4000 | -         | OK     |

**Localized:** X locales
**Skipped:** Y (already existed, use --force to overwrite)
```

## Translation Quality Guidelines

- **Natural language over literal translation.** Google's NLP understands context.
- **Market-specific keywords.** "Workout" in English might be "entrenamiento" in Spain but "ejercicio" in Latin America.
- **Cultural adaptation.** References to holidays, customs, or units should match the target market.
- **CJK special handling:** Chinese, Japanese, and Korean descriptions tend to be shorter than English equivalents. Do not pad with filler to match source length.
- **RTL languages (Arabic, Hebrew, Farsi, Urdu):** Ensure sentence structure is natural in RTL reading order.
- **German compound words:** German creates long compound words that eat into character limits. Plan for this in title and short_description.

## Handling Existing Translations

- If a target locale already has metadata files, **do not overwrite** unless the user explicitly asks (e.g., `--force` or "overwrite existing").
- When overwriting, back up the existing content by printing it in the output before writing the new version.

## Notes

- Run `gpc-aso-audit` after localization to verify keyword coverage and density in all locales.
- For incremental updates (e.g., only changelog for a new release), specify which fields to translate.
- The skill does not push to Google Play. Use `fastlane supply` to push after review.
