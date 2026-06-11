# chriswilson — Forward Deployed Operations

Single-page landing site. One HTML file, no build step, no frameworks, **zero external runtime dependencies** — everything (fonts, GSAP, Three.js) is vendored locally, so it works offline and loads fast.

## Stack

| Piece | What it does |
|---|---|
| `assets/vendor/three.min.js` (r158) | "Signal terrain" — the animated WebGL particle field in the hero |
| `assets/vendor/gsap.min.js` + `ScrollTrigger.min.js` (3.12.7) | Hero entrance, scroll reveals, word-by-word mission scrub, stat counters, magnetic buttons |
| `assets/fonts/space-grotesk-*.woff2` | Space Grotesk display font (latin, 400/500/700) |

## Behaviour notes

- **Mobile friendly** — fluid type via `clamp()`, all grids collapse, fewer particles + larger point size on small screens, custom cursor and magnetic buttons only activate on `pointer: fine` devices.
- **`prefers-reduced-motion`** — all animation is skipped, the WebGL field renders a single static frame, and every piece of content is visible without JS.
- **Graceful degradation** — if WebGL or JS fails, the page is fully readable; nothing is hidden by default.
- The hero render loop pauses when the hero scrolls off-screen (battery friendly).
- The nav clock shows live Belfast time (`Europe/London`).

## GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → pick the branch, root folder. The file is `index.html` so it serves at the repo root URL.

## Local preview

Open `index.html` in a browser, or `python3 -m http.server` from the repo root. No network needed.
