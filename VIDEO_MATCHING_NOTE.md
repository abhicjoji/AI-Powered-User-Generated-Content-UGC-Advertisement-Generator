# Video Matching Note

AdForge now auto-matches predetermined videos from filename conventions.

## How to add more videos

1. Drop your video into `public/ads/`
2. Name it with the category first
3. Restart the dev server or run `npm run sync:videos`

## Recommended filename format

Use:

```text
<category>--<anything-you-want>.mp4
```

Examples:

```text
fitness--runner-hook-01.mp4
skincare--serum-testimonial-02.mp4
smartwatch--night-run-01.mp4
fashion--ugc-vertical-03.mp4
```

## How matching works

- The `Category` field in the dashboard is checked first
- If that category matches a filename category, one of those videos is selected
- If the category field is blank, AdForge falls back to product name and description text
- If nothing matches, it falls back to the `default` category if present

## Best practice

- Type the category in the dashboard the same way you name the video category
- Keep related videos under the same category prefix so AdForge can rotate between them

Example:

- Dashboard category: `fitness`
- Matching files:
  - `fitness--runner-hook-01.mp4`
  - `fitness--runner-hook-02.mp4`
  - `fitness--recovery-angle-01.mp4`
