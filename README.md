# WashTower Helper

A mobile-first cheat sheet for the **LG WashTower WK22VKS6**: pick a ThinQ app cycle, then see the physical cycle and the exact settings to punch in by hand.

**Live:** <https://lolomojo.github.io/washtower-helper/>

## What it does

- Big **Wash** / **Dry** buttons with their own cartoon machine icons.
- Icon menu of all **9 wash** and **8 dry** ThinQ cycles from the household equivalents sheet.
- Manual-input card with the **base physical cycle**, 5-dot meters for **Temp / Spin / Soil** and the **extra options** as text. Dry cycles use **Temp + Dry Level / Time** instead of Spin and Soil.
- **Light / dark mode** — follows the OS by default, with a sun/moon toggle in the top bar. A manual choice is saved in `localStorage` under `washtower-theme`.
- **Copy settings** button copies a plain-text summary for sharing or keeping.
- Hash routes for every screen, e.g. `#/wash/towels` or `#/dry/air-dry`, so back/forward navigation works as expected.

## Files

- `index.html` — the whole app: HTML, CSS, JS, original cartoon SVG icons and embedded fonts. No build step and no network requests.
- `README.md` — this file.

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Updating cycles

All cycle content lives in the `DATA` object inside `index.html`. The comment above `DATA` documents how each 5-dot scale maps to panel levels. Rows come from the household `LG washtower equivalents.xlsx` sheet; the two Towels rows are displayed as **Towels** without the `(Toallas)` suffix.

## Notes

- Dot levels follow the WK22VKS6's 5-step scales. For timed dry programs the dot scale is relative (Shorter → Longer); exact minutes stay in the text.
- Tested in Chromium at 320–440 px and in the desktop phone-card view, in both themes.
- Not affiliated with LG.

## Credits

- Icons: original inline SVG illustrations drawn for this project.
- Fonts: [Baloo 2](https://fonts.google.com/specimen/Baloo+2) and [Nunito](https://fonts.google.com/specimen/Nunito), embedded under the [SIL Open Font License 1.1](https://openfontlicense.org).
