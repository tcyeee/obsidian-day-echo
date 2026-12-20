# Day Echo

When did the basil sprout? Day Echo puts your [Obsidian](https://obsidian.md) daily notes on one continuous timeline. Scroll back to that day and click its date to keep writing in the original note.

![Month view illustration. Three Markdown files in Daily become dated cards across May and June. Click 2026.06.02 to edit the note about the first sprout.](./public/timeline-en.png)

[简体中文](./README.zh-CN.md) · [Get Day Echo](https://obsidian.md/plugins?id=day-echo) · **Desktop only, Obsidian 1.13.0 or later**

## Install

1. In **Settings → Core plugins**, enable **Daily notes**. Check its **New file location**. Day Echo reads that folder and its subfolders on startup. A blank location means the whole vault.
2. In **Settings → Community plugins**, turn on community plugins if prompted. Select **Browse**, search for **Day Echo**, then **Install** and **Enable**.

For a manual install, download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/tcyeee/obsidian-day-echo/releases/latest). Put all three in `<vault>/.obsidian/plugins/day-echo/`, restart Obsidian and enable **Day Echo** under **Community plugins**.

> **Browsing leaves your files unchanged.** Day Echo records location and weather by default when it creates a note. To skip automatic lookups, turn off **Settings → Day Echo → Advanced (Beta) → Record location and weather on creation**.

## Find a day and keep writing

1. **Start with three notes.** Use existing entries or create these files in your daily notes folder (`Daily/` in the illustration).

   | File | Note body |
   | --- | --- |
   | `2026-05-30.md` | Sowed basil seeds. |
   | `2026-06-02.md` | The basil sprouted! |
   | `2026-06-05.md` | First pair of leaves. |

2. **Open the timeline.** Click the calendar-clock icon in the left ribbon (**Open Day Echo timeline**), or run **Day Echo: Open timeline** from the command palette (`Ctrl/Cmd + P`). In the default month view, scroll to June 2026. You’ll see both June entries followed by May.
3. **Click the date `2026.06.02`** to open `2026-06-02.md` in the editor. Add “Moved the pot to the kitchen window.” Obsidian saves the line in that same file. Reopen the timeline to see it on the card.

Just reading? Click the **card body** to preview the full entry. Press **Esc** to return to the timeline, or click the date in the preview to edit.

## Browse a longer journal

- **Month or year.** Switch with **M / Y** at the bottom right, or hold Ctrl, Cmd or Alt while scrolling. Year view shows up to six entries per year, favoring photos. Click **Show more** for the rest.
- **Scan the cards.** Preview text, lists, thumbnails and tags (except `#daily`) in one or two columns. Edits refresh automatically. The month or year stays visible as you scroll. After one screen, an arrow takes you back to the top.
- **From the editor.** Use the dates at the **bottom center** of a daily note to jump to the previous or next available entry, skipping gaps. In **Settings → Day Echo**, you can hide this navigation, switch to oldest first or customize the timeline heading.
- **Today.** Click the pencil at the bottom right to open or create today's note. In newest-first month view, look for today's card or **Start today's diary** at the top.

## Missing a note or command?

- **No command?** Enable **Daily notes** first, then restart Obsidian. Restart after changing the daily notes folder, too.
- **No card?** Use `YYYY-MM-DD.md` and include body text or a displayable image. Empty notes and notes with only properties are hidden. For other filenames, Day Echo can use a readable `created` property such as `created: 2026-06-02T09:00:00`. Bottom navigation requires date filenames.
- **Using a custom date format or nested folders?** Clicking a card's date always opens its source. The pencil and ratings target `YYYY-MM-DD.md` directly in the configured folder. They can create a second file for the same day.

## What can write to your notes?

**Energy and mood.** Right-click in the editor and choose **Insert echo interaction** to rate today and yesterday. For yesterday alone, paste this block into any note.

````markdown
```echo-interaction
date: yesterday
```
````

Selecting a score writes `energy` or `mood` (1–5 by default) to the target note's YAML properties, creating the file if needed. Use `today`, a date like `"2026-06-02"`, or omit `date` for both today and yesterday. You can customize the fields in settings.

**Location and weather.** With recording enabled, creating a file (even through a rating) can trigger a device location prompt. Day Echo sends coordinates to BigDataCloud for a place name or falls back to IP lookup via ip-api.com over HTTP. Open-Meteo receives coordinates for weather forecasts.

Day Echo can save the city, coordinates and weather in properties, append an `echo-location` block and update yesterday's weather if that note has coordinates.

Turning off **Show location & weather card in notes** removes the automatic block from today's note if present. It leaves recording on. Use the recording switch above to disable automatic lookups.

## Development

```bash
pnpm install
pnpm dev      # watch and rebuild
pnpm build    # type-check and build for production
pnpm test     # run unit tests with Vitest
```

[MIT License](./LICENSE) · Copyright © 2026 tcyeee
