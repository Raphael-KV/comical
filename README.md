<div align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Bangers&size=72&letterSpacing=9px&pause=1000&color=FFD000&center=true&vCenter=true&repeat=false&width=800&height=120&lines=COMICAL" alt="Typing SVG" /></a>
</div>

A comic book theme for **MyAnimeList**.

Supports both **Anime Lists** and **Manga Lists**.

## Preview

<!-- Upload a screenshot or GIF to your repo and link it here -->
![Comical Preview](preview.gif)

## Quick Install

1. Go to **Account Settings → List Style Design** on MyAnimeList and select any **Modern** preset.
2. Scroll down to **Add Custom CSS** and paste the snippet below.
3. Click **Save**.

```
@\import "https://cdn.jsdelivr.net/gh/Raphael-KV/comical@main/comical.css";

/* Optional HD Covers (replace USERNAME with your MAL username, then uncomment) */
/* @\import "https://malscraper.azurewebsites.net/covers/anime/USERNAME/presets/dataimagelinkbefore"; */
/* @\import "https://malscraper.azurewebsites.net/covers/manga/USERNAME/presets/dataimagelinkbefore"; */
/* @\import "https://shishiohub.github.io/Covers/dataimagelinkbefore.css"; */

:root {
  /* ---- PROFILE & TEXT ---- */
  --username: "MY ANIME LIST";
  --banner-tag: "ISSUE #01 // ANIME & MANGA ARCHIVE";
  --footer-text: "◀ TO BE CONTINUED // NEXT ISSUE!";

  /* Header avatar (direct image URL) */
  --avatar-image: url("https://cdn.myanimelist.net/images/characters/14/310613.jpg");
  --avatar-position: center 20%;

  /* ---- OPTIONAL CUSTOM ARTWORK ---- */
  /* Leave empty to use the built-in comic starburst & halftone artwork */
  --banner-image: url("");
  --banner-position: center 30%;
  --wallpaper-image: url("");

  /* Optional transparent PNG renders (banner right & viewport edges) */
  --character-render: url("");
  --left-render: url("");
  --right-render: url("");
}
```

> **Note:** Keep the backslash in `@\import` — MyAnimeList strips standard `@import` statements if the backslash is removed.

## Color & Style Overrides

You can override any palette variable inside your `:root` block in MAL without touching the main stylesheet:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `--bg-page` | `#041022` | Page background color |
| `--panel-dark` | `#120f0c` | Nav bar, modals, and sidebar background |
| `--row-bg-start` / `--row-bg-end` | `#561324` / `#1c070f` | Unhovered row gradient |
| `--accent-primary` | `#ffd000` | Primary highlight (yellow) |
| `--accent-secondary` | `#ff9100` | Secondary highlight (orange) |
| `--accent-blue-dark` | `#1868c4` | Action button fill (`Edit` / `More`) |
| `--text-light` / `--text-muted` | `#f2e8d5` / `#dec4a8` | Title and data text colors |

## Notes
- Sticky column header backdrop uses CSS `container-type: scroll-state` (supported in Chromium browsers; falls back to outlined transparent headers in Firefox/Safari).
- Want to self-host or edit the full stylesheet? Copy `comical.css` directly into MAL's Custom CSS editor and change `@import` on line 6 to `@\import`.
