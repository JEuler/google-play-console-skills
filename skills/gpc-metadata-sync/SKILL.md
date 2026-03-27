---
name: gpc-metadata-sync
description: Sync, validate, and manage Google Play metadata in fastlane format. Pull with `fastlane supply init`, validate locally, push with `fastlane supply`. Use when updating Google Play metadata or checking completeness.
---

# Google Play Metadata Sync

Manage Google Play metadata using fastlane's `supply` tool and local files.

## Metadata Layout

```
fastlane/metadata/android/
  {locale}/
    title.txt              (30 chars max)
    short_description.txt  (80 chars max)
    full_description.txt   (4,000 chars max)
    video.txt              (YouTube URL, optional)
    changelogs/
      {version_code}.txt   (500 chars max)
    images/
      phoneScreenshots/    (2-8 screenshots, PNG/JPEG)
      sevenInchScreenshots/
      tenInchScreenshots/
      icon.png             (512x512)
      featureGraphic.png   (1024x500)
      promoGraphic.png     (180x120, optional)
```

## Pull Metadata

```bash
# Initialize / pull all metadata from Google Play
fastlane supply init \
  --package_name "com.example.app" \
  --json_key "path/to/service-account.json" \
  --metadata_path "fastlane/metadata/android"
```

This downloads all localized metadata and images into the fastlane directory structure.

## Push Metadata

```bash
# Push all metadata to Google Play (dry run)
fastlane supply \
  --package_name "com.example.app" \
  --json_key "path/to/service-account.json" \
  --metadata_path "fastlane/metadata/android" \
  --skip_upload_apk true \
  --skip_upload_aab true \
  --skip_upload_images true \
  --validate_only true

# Push for real
fastlane supply \
  --package_name "com.example.app" \
  --json_key "path/to/service-account.json" \
  --metadata_path "fastlane/metadata/android" \
  --skip_upload_apk true \
  --skip_upload_aab true
```

## Validate Locally (No Network)

When asked to validate metadata, check these rules without calling any API:

### Character Limits

| File | Limit | Required |
|------|-------|----------|
| title.txt | 30 | Yes |
| short_description.txt | 80 | Yes |
| full_description.txt | 4,000 | Yes |
| changelogs/*.txt | 500 | No |
| video.txt | URL | No |

### Validation Steps

1. **Scan locale directories** under `fastlane/metadata/android/`
2. **For each locale**, check:
   - Required files exist and are non-empty
   - Character counts within limits
   - No trailing newlines inflating character count (strip trailing whitespace before counting)
   - Changelog files named with numeric version codes only
3. **Report** per-locale status as a table

### Validation Output

```
| Locale | Title | Short Desc | Full Desc | Changelog | Status |
|--------|-------|------------|-----------|-----------|--------|
| en-US  | 28/30 | 75/80     | 3200/4000 | v42 (OK)  | PASS   |
| de-DE  | 31/30 | 65/80     | 2800/4000 | missing   | FAIL   |
```

## Quick Field Updates

To edit a single field, modify the text file directly:

```bash
# Edit title for en-US
echo -n "MyApp: Fitness Tracker" > fastlane/metadata/android/en-US/title.txt

# Edit short description
echo -n "Track workouts, plan meals, reach your fitness goals" > fastlane/metadata/android/en-US/short_description.txt
```

Use `echo -n` to avoid trailing newlines.

## Adding a New Locale

```bash
# Create locale directory
mkdir -p fastlane/metadata/android/fr-FR/changelogs

# Copy from default locale as starting point
cp fastlane/metadata/android/en-US/title.txt fastlane/metadata/android/fr-FR/
cp fastlane/metadata/android/en-US/short_description.txt fastlane/metadata/android/fr-FR/
cp fastlane/metadata/android/en-US/full_description.txt fastlane/metadata/android/fr-FR/
```

Then translate the copied files. Use `gpc-localize-metadata` skill for AI-assisted translation.

## Adding a Changelog

```bash
# Get current version code from your app's build.gradle
# Then create the changelog file
echo -n "Bug fixes and performance improvements" > fastlane/metadata/android/en-US/changelogs/42.txt
```

## Diff Before Push

Before pushing, review what changed:

```bash
# Pull current state to a temp directory
fastlane supply init \
  --package_name "com.example.app" \
  --json_key "path/to/service-account.json" \
  --metadata_path "/tmp/current-metadata"

# Diff
diff -r /tmp/current-metadata fastlane/metadata/android/
```

## Google Play Supported Locales

Common locales: `en-US`, `en-GB`, `de-DE`, `fr-FR`, `fr-CA`, `es-ES`, `es-419`, `it-IT`, `pt-BR`, `pt-PT`, `ja-JP`, `ko-KR`, `zh-CN`, `zh-TW`, `ru-RU`, `ar`, `he`, `hi-IN`, `tr-TR`, `nl-NL`, `pl-PL`, `sv-SE`, `da-DK`, `nb-NO`, `fi-FI`, `id`, `ms`, `th`, `vi`, `uk`, `cs-CZ`, `hu-HU`, `ro`, `sk`, `hr`, `bg`, `el-GR`

Full list: 77+ locales. Run `fastlane supply init` to see which your app currently has.

## Notes

- `fastlane supply init` overwrites local files with what's currently on Google Play.
- `fastlane supply` pushes everything: metadata + images unless skipped with flags.
- Always use `--skip_upload_apk true --skip_upload_aab true` when only pushing metadata.
- Google Play API requires a service account JSON key from Google Cloud Console.
- Changes pushed to Google Play are live immediately (no review step for metadata-only changes, unless the app is flagged).
