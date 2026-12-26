# Sunday Roast Timer

Tell it when dinner is. It works backwards through every dish so the potatoes, the bird and the gravy land together.

**Live site:** https://vadym-rogynskyi.github.io/sunday-roast-timer/

![Screenshot of Sunday Roast Timer](cover.jpg)

## What it does

- Backwards schedule for up to nine dishes at once
- Oven conflicts flagged when temperatures clash
- Weight-based roasting times
- Live kitchen mode with spoken-style next step and alarms
- Adds your own dishes and remembers them

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
