# Google Play Console Skills

Claude Code skills for Google Play Console ASO, metadata sync, and localization. Works with [fastlane supply](https://docs.fastlane.tools/actions/supply/).

## Skills

| Skill | Description |
|-------|-------------|
| `gpc-aso-audit` | Offline ASO audit: keyword density, character limits, policy compliance, cross-locale gaps, competitor analysis |
| `gpc-metadata-sync` | Pull/push/validate Google Play metadata via fastlane supply |
| `gpc-localize-metadata` | AI-powered translation across 20+ locales with keyword optimization per market |

## Setup

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- [fastlane](https://fastlane.tools/) installed (`gem install fastlane`)
- Google Play service account JSON key ([setup guide](https://docs.fastlane.tools/actions/supply/#setup))

### Install Skills

Clone this repo and symlink the skills into your Claude Code skills directory:

```bash
git clone https://github.com/JEuler/google-play-console-skills.git ~/.agents/google-play-console-skills

# Symlink each skill
ln -s ~/.agents/google-play-console-skills/skills/gpc-aso-audit ~/.claude/skills/gpc-aso-audit
ln -s ~/.agents/google-play-console-skills/skills/gpc-metadata-sync ~/.claude/skills/gpc-metadata-sync
ln -s ~/.agents/google-play-console-skills/skills/gpc-localize-metadata ~/.claude/skills/gpc-localize-metadata
```

## Usage

### 1. Pull metadata from Google Play

```bash
fastlane supply init \
  --package_name "com.your.app" \
  --json_key "path/to/service-account.json"
```

This creates `fastlane/metadata/android/{locale}/` with your current store listing.

### 2. Run ASO audit

In Claude Code:

```
/gpc-aso-audit
```

Gets you: keyword density analysis, character limit checks, policy violations, title keyword coverage, first-paragraph optimization, and cross-locale gap detection.

### 3. Localize to new markets

```
/gpc-localize-metadata
```

Translates title, short description, full description, and changelogs with market-specific keyword adaptation (not just word-for-word translation).

### 4. Push back to Google Play

```bash
fastlane supply \
  --package_name "com.your.app" \
  --json_key "path/to/service-account.json" \
  --skip_upload_apk true \
  --skip_upload_aab true
```

## Google Play vs Apple ASO

The key difference: **Google Play indexes the full description for search.** Apple does not.

This means:
- Keyword density in descriptions directly affects Google Play rankings
- There is no separate "keywords" field on Google Play
- Description optimization is the highest-value ASO activity on Android
- The `gpc-aso-audit` skill focuses heavily on keyword density analysis

## Metadata Format (fastlane)

```
fastlane/metadata/android/
  en-US/
    title.txt              (30 chars)
    short_description.txt  (80 chars)
    full_description.txt   (4,000 chars)
    changelogs/
      42.txt               (500 chars, per version code)
    images/
      phoneScreenshots/
      featureGraphic.png
      icon.png
  de-DE/
    title.txt
    short_description.txt
    full_description.txt
    ...
```

## License

MIT
