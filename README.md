<div align="center">
  <a href="https://github.com/Raphael-KV/comical">
    <img src="https://readme-typing-svg.demolab.com?font=Bangers&size=72&letterSpacing=9px&pause=1000&color=FFD000&center=true&vCenter=true&repeat=false&width=800&height=120&lines=COMICAL" alt="Comical" />
  </a>

  <h3>A comic book theme for MyAnimeList.</h3>
  <p>Supports Anime & Manga lists • Custom banners & wallpapers • Character Renders • Customizable colors</p>
</div>


---
## Preview


<p align="center">
  <img src="https://github.com/user-attachments/assets/2c5897ce-5ca8-444d-a431-180644b93ebd" alt="Comical Preview" width="100%" />
</p>

<details>
<summary><strong>View more screenshots</strong></summary>

<br />

| Default Banner | Custom Banner |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/7cdefd66-c40e-4afc-b83f-20ad8a1093c2" alt="Home Screen with Default Banner" width="100%" /> | <img src="https://github.com/user-attachments/assets/3d18d95a-eb3d-43e9-82a8-5b3b831f3aa3" alt="Home Screen with Custom Banner" width="100%" /> |

<table>
  <thead>
    <tr>
      <th align="center" width="69%">Row Hover</th>
      <th align="center" width="31%">Sidebar</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/d0a5126c-2ac1-4239-8833-1f9b8bda65d9" alt="List Hover State" width="100%" />
      </td>
      <td rowspan="3" align="center" valign="middle">
        <img src="https://github.com/user-attachments/assets/4dc0b8bb-7b4d-4c4e-96ea-113b43d0aadd" alt="Sidebar" width="100%" />
      </td>
    </tr>
    <tr>
      <th align="center">Expanded Details</th>
    </tr>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/94f246e9-8666-4e92-9256-c12b913e699b" alt="List Expanded More View" width="100%" />
      </td>
    </tr>
  </tbody>
</table>

</details>

---

## Quick Install

1. Go to **Account Settings → List Style Design** on MyAnimeList and select any **Modern** preset.
2. Scroll down to **Add Custom CSS** and paste the snippet below.
3. *(Optional)* Replace the placeholder URLs and text inside `:root` to add your own profile picture, banner, or wallpaper.
4. Click **Save**.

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

  /* ---- OPTIONAL COLOR OVERRIDES (uncomment any line to change the hex color codes) ---- */
  /* --bg-page: #041022; */
  /* --panel-dark: #120f0c; */
  /* --row-bg-start: #561324; */
  /* --row-bg-end: #1c070f; */
  /* --accent-primary: #ffd000; */
  /* --accent-secondary: #ff9100; */
  /* --accent-blue-dark: #1868c4; */
  /* --text-light: #f2e8d5; */
  /* --text-muted: #dec4a8; */
}
```

> [!NOTE]
> Keep the backslash in `@\import`, MyAnimeList strips standard `@import` statements if the backslash is removed.

### (Optional) Customizing Images & Focal Point

- **Profile Picture, Banner & Wallpaper:** <br>Paste a **direct image URL** inside `url("...")` for `--avatar-image`, `--banner-image`, or `--wallpaper-image`.<br>Leave `url("")` blank to keep the default placeholders.
- **Framing (`--avatar-position` & `--banner-position`):** <br>Controls which part of the image stays in frame (`left/right` `up/down`). Use simple words like `center top`, `center`, or `center bottom`, or fine-tune with a percentage (`center 20%` focuses near the top, `center 80%` focuses near the bottom).


---

## Color & Style Overrides

Uncomment any color line at the bottom of your `:root` snippet (remove `/*` and `*/`) and swap the hex code:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `--bg-page` | `#041022` | Page background color |
| `--panel-dark` | `#120f0c` | Nav bar, modals, and sidebar background |
| `--row-bg-start` / `--row-bg-end` | `#561324` / `#1c070f` | Unhovered row gradient |
| `--accent-primary` | `#ffd000` | Primary highlight (yellow) |
| `--accent-secondary` | `#ff9100` | Secondary highlight (orange) |
| `--accent-blue-dark` | `#1868c4` | Action button fill (`Edit` / `More`) |
| `--text-light` / `--text-muted` | `#f2e8d5` / `#dec4a8` | Title and data text colors |

---

## Notes

- In case you want to self-host or edit the full stylesheet, copy `comical.css` directly into MAL's Custom CSS editor and change `@import` on line 6 to `@\import`.
- Sticky column header backdrop uses CSS `container-type: scroll-state` (supported in Chromium browsers; falls back to outlined transparent headers in Firefox and Safari).

## License

Released under the [MIT License](LICENSE).
