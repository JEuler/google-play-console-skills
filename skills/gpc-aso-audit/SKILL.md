---
name: gpc-aso-audit
description: Run an offline ASO audit on Google Play metadata in fastlane format under `fastlane/metadata/android/`. Analyzes title, short description, full description keyword optimization, character limits, localization gaps, and keyword density.
---

# Google Play ASO Audit

Run a comprehensive offline ASO audit against local Google Play metadata in fastlane format. No network calls required for core checks.

## Key Difference from Apple ASO

Google Play indexes **title + short description + full description** for search. Apple only indexes title + subtitle + keywords. This means description optimization is critical on Google Play, and there is no separate "keywords" field to manage.

## Preconditions

- Metadata exists locally in fastlane format at `fastlane/metadata/android/` (or a user-specified path).
- If metadata was pulled via `fastlane supply init`, it is already in the correct format.
- If metadata was manually created, verify it follows the fastlane directory structure.
- A Google Play service account JSON key is required to pull or push metadata. Ask the user for the key path if not already known.

## Pulling Metadata

If metadata does not exist locally, pull it from Google Play before auditing:

```bash
fastlane supply init \
  --json_key "PATH_TO_KEY.json" \
  --package_name "com.example.app" \
  --metadata_path fastlane/metadata/android
```

**Gotcha:** The target directory must NOT already exist or `fastlane supply init` will skip the download with a warning "Metadata already exists at path". If the directory exists but is empty or stale, remove it first (`rm -rf fastlane/metadata/android`) and re-run.

## Before You Start

1. Read `references/aso_rules.md` to understand Google Play indexing rules and policy constraints.
2. Identify the **default locale** directory (usually `en-US`). Ask the user if unclear.
3. Scan all locale directories to determine the full localization scope.

## Metadata File Paths

- **Title**: `fastlane/metadata/android/{locale}/title.txt` (30 chars)
- **Short description**: `fastlane/metadata/android/{locale}/short_description.txt` (80 chars)
- **Full description**: `fastlane/metadata/android/{locale}/full_description.txt` (4,000 chars)
- **Changelogs**: `fastlane/metadata/android/{locale}/changelogs/{version_code}.txt` (500 chars)
- **Video**: `fastlane/metadata/android/{locale}/video.txt` (YouTube URL)

## Phase 1: Offline Checks

Run these 8 checks against the local metadata directory. No network calls required.

### 1. Character Limit Violations

Check every field against its limit. This is the only hard-fail check.

| Field | Limit |
|-------|-------|
| title.txt | 30 |
| short_description.txt | 80 |
| full_description.txt | 4,000 |
| changelogs/*.txt | 500 |

```
Severity: CRITICAL
Example:  title.txt is 35/30 characters in en-US - will be REJECTED by Google Play
```

### 2. Missing Fields

Flag empty or missing required files: `title.txt`, `short_description.txt`, `full_description.txt`.

```
Severity: ERROR
Example:  short_description.txt missing for locale de-DE
```

### 3. Field Utilization

Flag fields using less than their recommended minimum:

| Field | Minimum | Limit | Rationale |
|-------|---------|-------|-----------|
| Title | 25 chars | 30 | Maximize keyword inclusion |
| Short description | 60 chars | 80 | 75%+ usage recommended |
| Full description | 2000 chars | 4000 | Thin content hurts rankings and conversion |

```
Severity: WARNING
Example:  short_description is 42/80 characters (53%) - 38 characters of keyword opportunity unused
```

### 4. Keyword Density Analysis

This is the core Google Play ASO check. Analyze keyword usage across all three indexed fields.

**Steps:**
1. Read `title.txt` - extract keyword tokens
2. Read `short_description.txt` - extract keyword tokens
3. Read `full_description.txt` - perform density analysis
4. Build a combined keyword frequency map

**Tokenization:**
- **Latin/Cyrillic scripts:** split by whitespace, strip punctuation, lowercase. Remove stop words (the, a, an, is, are, with, for, and, or, to, in, of, on, at, by, your, you, our, this, that, it, from, as, be, has, have, was, were, will, can, do, all, but, not, so, if, we, up, out, get, no, just, its, also, more, most, each, may, new, one, two).
- **CJK scripts:** segment by character/character-group. Whitespace tokenization does not work for CJK.
- **Arabic:** split by whitespace, generate prefix-stripped variants (remove ال prefix).

**Density check for full_description:**
- Primary keywords (from title): should appear 3-5 times in description
- Secondary keywords (from short_description but not in title): should appear 2-3 times
- Any keyword appearing 6+ times per 1000 characters: flag as potential stuffing
- Any primary keyword appearing 0 times in description: flag as missed opportunity

```
Severity: WARNING (under-use) / ERROR (stuffing)
Example:  "fitness" appears 12 times in description (3.2%) - potential keyword stuffing
Example:  "tracker" from title not found in description - missed ranking opportunity
```

### 5. Title Keyword Coverage & Cross-Field Relevance

Check that the primary keywords from the title appear in both short_description and full_description. Google uses cross-field relevance.

**Also check problem/solution keyword coverage across title + short_description combined:**
- Identify the "problem" keyword (e.g., "alcohol", "smoking", "anxiety") and "solution" keyword (e.g., "sobriety", "quit", "calm")
- Both concepts should appear in at least 2 of the 3 indexed fields (title, short_description, full_description)
- If the title covers one concept, the short_description should cover the other (users search with both problem-language and solution-language)
- Repeat this check for EVERY locale, not just the default

```
Severity: WARNING
Example:  Primary keyword "meditation" from title not found in short_description
Example:  "alcohol" (problem keyword) missing from short_description in ja-JP - users searching the problem term won't match
```

### 6. First-Paragraph Optimization

The first 167 characters of full_description are visible before "Read more". Check that:
- At least one primary keyword (from title) appears in the first 167 characters
- The text is compelling (not just a keyword list)
- It forms a complete thought (not cut off mid-sentence at the 167-char boundary)

```
Severity: WARNING
Example:  No title keywords found in first 167 characters of full_description
Example:  First paragraph appears cut off at character 167 - consider restructuring
```

### 7. Policy Compliance

Check for Google Play policy violations:
- ALL CAPS in title (more than 50% uppercase)
- Emoji in title
- Prohibited terms in title: "free", "best", "#1", "top", "number one", "sale"
- Excessive emoji in short_description (more than 2)
- Repetitive text blocks in full_description (same sentence appearing 2+ times)
- Excessive Unicode symbols (stars, arrows, etc.) used as decoration (more than 10 instances)

```
Severity: ERROR
Example:  title contains "BEST" - violates Google Play misleading metadata policy
Example:  title contains emoji - violates Google Play policy
```

### 8. Cross-Locale Coverage Gaps

Compare metadata across all available locales:

**a) Missing locale coverage:**
- List all locale directories present
- Flag locales with only partial files (e.g., title exists but no description)

**b) Untranslated content:**
- Compare each non-default locale's full_description against the default locale
- Flag locales where text is identical to the default (likely not translated)
- For title and short_description, also check for identical content

**c) Regional pair differentiation:**
- Compare regional variants that should have different vocabulary:
  - pt-BR vs pt-PT (Brazilian vs European Portuguese)
  - es-ES vs es-US/es-419 (Castilian vs LATAM Spanish)
  - zh-CN vs zh-TW (Simplified vs Traditional Chinese)
  - en-US vs en-GB (American vs British English)
- Flag pairs where full_description is identical, as these represent missed localization opportunities
- Regional variants should differ in vocabulary and phrasing, not just be copies

```
Severity: WARNING
Example:  pt-BR and pt-PT full_description are identical - should use regional vocabulary
Example:  es-ES and es-US have the same content - adapt for LATAM vs Castilian markets
```

**d) Changelog coverage:**
- Find the latest changelog version_code
- Check which locales have it and which don't

```
Severity: WARNING
Example:  fr-FR full_description identical to en-US - likely not translated
Example:  8 locales missing changelog for version code 42
```

## Phase 2: Keyword Gap Analysis (Optional)

If the user provides competitor app package names or app names, perform comparative keyword analysis.

### Steps

1. **Extract keywords from competitors**: If the user provides links to Google Play listings, use WebFetch to scrape visible metadata (title, short description, description). Extract keyword tokens.

2. **Build competitor keyword map**: For each competitor, build token frequency map from their indexed fields.

3. **Diff against local metadata**: Find keywords that appear in 2+ competitors but not in the audited app's metadata.

4. **Rank gaps by frequency**: Keywords present in more competitors are higher priority.

5. **Suggest placement**: For each gap keyword, recommend whether to add to:
   - Title (if space allows and it's a primary keyword)
   - Short description (for secondary keywords)
   - Full description (weave into existing paragraphs naturally)

### Skip Conditions

- No competitors provided: skip with note "Provide competitor package names for gap analysis"
- WebFetch unavailable: skip with note "WebFetch needed for competitor scraping"

## Output Format

Present results as a single audit report.

```
### Google Play ASO Audit Report

**App:** [title from default locale]
**Default Locale:** [locale]
**Metadata path:** [path]
**Locales found:** [count] ([list])

#### Field Utilization (Default Locale)

| Field | Content (preview) | Length | Limit | Usage |
|-------|-------------------|--------|-------|-------|
| Title | ... | X | 30 | X% |
| Short Description | ... | X | 80 | X% |
| Full Description | (first 80 chars)... | X | 4,000 | X% |
| Latest Changelog | (first 80 chars)... | X | 500 | X% |

#### Keyword Analysis (Default Locale)

**Primary keywords** (from title): [list]
**Secondary keywords** (from short description): [list]

| Keyword | In Title | In Short Desc | In Full Desc | Desc Count | Density |
|---------|----------|---------------|--------------|------------|---------|
| keyword1 | YES | YES | YES | 4 | 1.2% |
| keyword2 | no | YES | no | 0 | 0% |

#### Audit Findings

| # | Check | Severity | Field | Locale | Detail |
|---|-------|----------|-------|--------|--------|
| 1 | Keyword density | ERROR | full_description | en-US | "fitness" repeated 12x |
| 2 | Utilization | WARNING | short_description | en-US | 42/80 chars (53%) |

**Summary:** X critical, Y errors, Z warnings across N locales

#### Keyword Gap Analysis (Competitors)

*(Only if competitors were analyzed)*

| Keyword | Competitors Using | In Your Metadata? | Suggested Placement |
|---------|-------------------|--------------------|--------------------|
| keyword1 | 3/4 | no | Short description |

#### Recommendations

1. [Highest priority - critical/errors first]
2. [Keyword density fixes]
3. [Utilization improvements]
4. [Localization gaps]
5. [Keyword gap opportunities]
```

## Pushing Changes to Google Play

After making fixes to metadata files, **always ask the user before pushing** to Google Play. Never push without explicit confirmation.

When the user confirms, push with:

```bash
fastlane supply \
  --json_key "PATH_TO_KEY.json" \
  --package_name "com.example.app" \
  --metadata_path fastlane/metadata/android \
  --skip_upload_apk true \
  --skip_upload_aab true \
  --skip_upload_images true \
  --skip_upload_screenshots true \
  --skip_upload_changelogs true
```

Remove `--skip_upload_images` and `--skip_upload_screenshots` if the user also wants to push visual assets.

**Important:** Fastlane metadata is typically NOT version-controlled in git. It is synced state managed via `fastlane supply`. Do not commit metadata files to git or modify `.gitignore` to track them unless the user explicitly asks.

## Notes

- All checks are offline against local files. No Google Play API access needed.
- Keyword density analysis is the highest-value check for Google Play (unlike Apple where description is not indexed).
- Google Play's algorithm uses semantic understanding, so natural language > keyword stuffing.
- Run this after pulling metadata with `fastlane supply init` or after manual edits.
- After making changes, re-run the audit to verify fixes.
- For competitor gap analysis, provide Play Store URLs or package names.
- **CJK utilization thresholds:** CJK characters (Chinese, Japanese, Korean) carry more semantic weight per character than Latin scripts. A 2,500-char CJK description is roughly equivalent to a 3,500+ Latin description. Adjust the 2,000-char minimum to 1,500 for CJK locales, but still flag anything under that.
- **Character counting:** Google Play counts accented characters (á, ã, ç, etc.) differently than `wc -m`. For accented-heavy languages (pt-BR, fr-FR, de-DE, es), keep ~100 chars below the limit to avoid upload rejections. Also note that `wc -m < file` includes the trailing newline character, so subtract 1 from the count for accurate measurement, or use `echo -n "$(cat file)" | wc -m` instead.
- **Metadata path conflict:** The default `fastlane supply init` output path (`./metadata/`) may conflict with Apple's asc metadata directory. Always specify `--metadata_path fastlane/metadata/android` explicitly.
- **Play Store page scraping:** The Google Play web listing is JavaScript-rendered. WebFetch alone cannot extract metadata. Use Playwright (browser_navigate + browser_snapshot) to scrape competitor listings for gap analysis.
