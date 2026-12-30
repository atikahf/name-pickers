# Random Name Pickers

Six static pages. No build step, no server. Each page is one self-contained HTML file.

| Page | File |
|---|---|
| Landing page | `index.html` |
| Wild Catch Picker | `wild-catch-picker.html` |
| Seafarer's Wheel | `seafarers-wheel.html` |
| Rubber Duck Derby | `rubber-duck-derby.html` |
| Mystery Door Picker | `mystery-door-picker.html` |
| Last One Standing | `last-one-standing.html` |
| Treasure Dig | `treasure-dig.html` |
| Lantern Release (Gongxi Raya lucky draw, sky) | `lantern-release.html` |
| Lantern River (Gongxi Raya lucky draw, river) | `lantern-river.html` |

## Host on GitHub Pages
1. On GitHub, create a new repository (public, unless you have a paid plan).
2. Upload every file in this folder to the repository root (Add file > Upload files), then commit.
3. Open Settings > Pages. Under Build and deployment choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute your site is at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Notes
- Fonts load from Google Fonts. Offline, the pages fall back to system fonts.
- Settings and name lists are saved in each visitor's own browser (localStorage). They are not shared.
- Winners are chosen up front with the browser's secure random generator, and the animation lands on that name.
- Over 150 names, Wild Catch Picker and Treasure Dig show a random subset of spots that always includes the winner. Over 160 names, Last One Standing tiles show no letters.
- To change a page, edit its HTML file directly. Names are defined in the page's script.
