# OUTPOST — Forward Deployed Operations

Landing page for a forward deployed operations agency. One HTML file, no build step.

## Stack

- **Three.js** — animated particle-terrain hero scene (custom point shader, mouse parallax)
- **GSAP + ScrollTrigger** — preloader, line reveals, scrubbed manifesto, pinned horizontal "Deployment Protocol" section, stat counters
- Vendored locally in `assets/vendor/` so the page has no CDN script dependency. The only network request is Google Fonts (Archivo + JetBrains Mono), with system-font fallbacks offline.

## Behaviour notes

- **Mobile**: the horizontal protocol section stacks vertically below 1024px; the particle scene drops segment density and pixel ratio; the custom cursor only activates on `pointer: fine` devices.
- **Reduced motion**: `prefers-reduced-motion` disables the preloader, scene, marquee, and all scroll animation — content renders immediately.
- **No JS**: a `<noscript>` style hides the preloader and reveals all content.
- The hero scene pauses when scrolled out of view or when the tab is hidden.

## GitHub Pages

Settings → Pages → Source: "Deploy from a branch" → pick the branch, root folder. The file is `index.html` so it serves at the repo root URL.

## Local preview

Open `index.html` in a browser, or run any static server from the repo root (e.g. `npx http-server`).
