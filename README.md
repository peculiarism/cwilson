# chriswilson — personal site

Single-page personal site. One HTML file, no build step, no frameworks.

## Images

Drop your image files into `assets/` with these exact names:

| File | Where it appears |
|---|---|
| `assets/chris.jpg` | Hero portrait (3:4 crop works best) |
| `assets/about.jpg` | What I Do section (4:3 crop) |
| `assets/founder-labs.png` | Founder Labs card logo |
| `assets/invest-ni.png` | "Funded by Invest NI" chip on the Founder Labs card (sits on a white block) |
| `assets/ormeau-labs.png` | Ormeau Labs card logo |

Until a file exists, the page shows a styled placeholder block (or hides the logo slot), so nothing breaks in the meantime.

## GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → pick the branch, root folder. The file is `index.html` so it serves at the repo root URL.

## Local preview

Open `index.html` in a browser. Everything is inline; the only network dependency is Google Fonts, and the page falls back to system fonts offline.
