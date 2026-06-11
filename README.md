# chriswilson — personal site

Single-page personal site. One HTML file, no build step, no frameworks to install — GSAP and Three.js are vendored into `assets/vendor/` so there are zero runtime CDN dependencies.

## What's in the experience

- **Three.js particle terrain** behind the hero — a flowing field of brand-green/gold points that reacts to the pointer and fades out as you scroll. Falls back to a CSS gradient if WebGL (or ES modules) is unavailable.
- **GSAP choreography** — preloader counter, masked line reveals on the headline (SplitText), word-by-word scrub on the manifesto, animated stat counters, rule-draw reveals on the work index, magnetic buttons and a custom cursor.
- **Respects `prefers-reduced-motion`** — all animation is skipped and content renders statically.
- The preloader runs once per browser session, then skips itself.

## Images

Drop your image files into `assets/` with these exact names:

| File | Where it appears |
|---|---|
| `assets/chris.jpg` | Portrait in the "What I do" section (3:4 crop works best) |
| `assets/founder-labs.png` | Founder Labs work entry logo |
| `assets/invest-ni.png` | "Funded by Invest NI" chip on the Founder Labs entry (sits on a white block) |
| `assets/ormeau-labs.png` | Ormeau Labs work entry logo |

Until a file exists, the page shows a styled placeholder block (or hides the logo slot), so nothing breaks in the meantime.

## Testimonials

The previous "What people say" section is parked until real quotes exist — placeholder cards undercut the design. Add a section between Toolkit and Contact when you have them.

## GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → pick the branch, root folder. The file is `index.html` so it serves at the repo root URL.

## Local preview

Run a local server from the repo root for the full experience (the Three.js scene loads as an ES module, which browsers block over `file://`):

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly from disk still works — everything except the WebGL background, which gracefully falls back to a gradient. Fonts are self-hosted in `assets/fonts/`, so the page is fully offline-capable.
