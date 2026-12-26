# Meniscus — Liquid Tab Bar

An interactive liquid meniscus tab bar with critically damped spring physics, dynamic SVG notch geometry, drag-to-scrub bead interaction, ambient glow blending, and smooth heading transitions.

## Live Preview

- **Light Mode:** [https://sirnaeemasghar.github.io/meniscus/](https://sirnaeemasghar.github.io/meniscus/)
- **Dark Mode:** [https://sirnaeemasghar.github.io/meniscus/?theme=dark](https://sirnaeemasghar.github.io/meniscus/?theme=dark)

> Tap any tab, drag the glowing bead across the bar, or use keyboard arrows (`ArrowLeft` / `ArrowRight` / `Home` / `End`).

## Features

- **Liquid Meniscus Geometry:** Real-time SVG path (`socketPath`) that dynamically reshapes its concave shoulders around the bead based on velocity and drag direction.
- **Spring Physics:** Critically damped spring simulation with velocity-coupled bead squash/stretch and smooth ambient glow interpolation between tab accents.
- **Interactions:** Click/tap tabs, drag-to-scrub with pointer capture, and full keyboard navigation (`Home`, `End`, Arrow keys) with `prefers-reduced-motion` support.
- **Light & Dark Themes:** Light mode by default; append `?theme=dark` to the URL for dark mode.
- **Self-Contained:** Single-file `index.html` with zero external asset, font, or CDN dependencies.

## Color Palette

| Tab | Accent |
| --- | --- |
| Home | `#c9f24a` |
| Profile | `#ffd23f` |
| Messages | `#ffa02e` |
| Camera | `#ff6a45` |
| Settings | `#ff4d7d` |

## Run Locally

Open `index.html` directly in any modern browser, or serve the directory locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (or `http://localhost:8000/?theme=dark` for dark mode).
