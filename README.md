# Meniscus — Liquid Tab Bar

An interactive, single-file liquid tab bar inspired by surface-tension meniscus geometry. As you switch tabs or drag the glowing bead across the bar, a dynamic SVG socket carves concave liquid shoulders around the bead while a critically damped spring drives its motion, squash-and-stretch deformation, ambient background glow, icon lift, and headline transitions.

## Live Preview

- **Light Mode:** [https://sirnaeemasghar.github.io/meniscus/](https://sirnaeemasghar.github.io/meniscus/)
- **Dark Mode:** [https://sirnaeemasghar.github.io/meniscus/?theme=dark](https://sirnaeemasghar.github.io/meniscus/?theme=dark)

> Tap any tab, drag the glowing bead horizontally along the bar, or navigate with your keyboard (`ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown`, `Home`, `End`).

---

## How It Works

### 1. Dynamic Liquid Meniscus (`socketPath`)
Instead of masking or blurring static shapes, the dock renders a crisp, real-time SVG `<path>` whose top edge wraps smoothly around the floating bead:
- Two tangent arcs ("wings") meet the flat top edge of the bar and the circular socket of radius `RB = D / 2 + 6`.
- As the bead moves, velocity asymmetrically stretches the trailing and leading shoulder radii (`S * (1 + 0.06 * |v| ± 0.4 * v)`), creating an authentic surface-tension pull.
- On resize, a `ResizeObserver` recalculates tab slot centers, bar corner radius (`R`), bead diameter (`D`), and shoulder radius (`S`), keeping the notch responsive at any width up to `460px`.

### 2. Critically Damped Spring Physics
- Driven by a `requestAnimationFrame` loop with fixed sub-stepping (`1/240s`, clamped to `1/30s` max frame delta) for stable motion across refresh rates.
- Uses **critical damping** (`damping = 2 * √stiffness`) so the bead snaps smoothly without rubbery overshoot:
  - Default release stiffness: `140`
  - Active drag stiffness: `900`
  - Default liquid deformation factor: `1`
  - Default dock height: `78px`
- The bead itself applies velocity-coupled squash and stretch (`scale(s, 1/s)` where `s = 1 + 0.06 * min(|v|, 1)`).

### 3. Ambient Glow, Icons & Transitions
- **Color Blending:** RGB accent channels are smoothly interpolated between neighboring tabs into `--mn-glow`, dynamically tinting the bead gradient, halo glow, and inner ring.
- **Icon & Label Motion:** Proximity to the bead is mapped through a smoothstep curve into each tab's `--mn-t` variable, lifting the active icon into the bead (`--mn-rise`), blending its stroke color with `color-mix()`, and revealing its label underneath (or across tabs while dragging).
- **Stage Headline Transitions:** Switching tabs animates the hero heading and subtitle via Framer Motion `AnimatePresence` (`mode="popLayout"`) with vertical drift and subtle blur (`6px` → `0px` → `6px`), synchronized with a `0.6s` radial ambient background glow shift.

---

## Tabs, Copy & Color Palette

| Tab | Subtitle | Accent |
| --- | --- | --- |
| **Home** | *Everything, on one surface.* | `#c9f24a` |
| **Profile** | *You, as the app sees you.* | `#ffd23f` |
| **Messages** | *Three unread. All of them kind.* | `#ffa02e` |
| **Camera** | *Point it. It already focused.* | `#ff6a45` |
| **Settings** | *Fewer switches. Better defaults.* | `#ff4d7d` |

### Theme Surfaces

| Token | Light Mode (default) | Dark Mode (`?theme=dark`) |
| --- | --- | --- |
| Background | `#f3eef8` → `#e2daec` with `#ffffff` top radial | `#2b2138` → `#110c18` with `#342846` top radial |
| Dock plate | `#ffffff` → `#f1edf6` | `#1b1529` → `#0c0814` |
| Rim highlight | `#ffffff` (`1.0` → `0.4` opacity) | `#ffffff` (`0.6` → `0.06` opacity) |
| Inactive icon | `#6b6478` | `#a79eb8` |
| Active icon | `#1a1420` | `#1a1420` |
| Text | `#1a1420` / `#5d5470` | `#f6f2f8` / `#bcb3ca` |

---

## Interactions & Accessibility

- **Click / Tap:** Selects a tab and animates the bead to its slot.
- **Drag-to-Scrub:** Moving a pointer `7px` or more engages pointer capture (`setPointerCapture`), lets you scrub fluidly across tabs while revealing labels, and snaps to the nearest tab on release.
- **Keyboard Support:** `role="tablist"` / `role="tab"` with roving `tabIndex`, `aria-selected`, `aria-live="polite"` headline announcements, and support for `ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown`, `Home`, and `End`.
- **Reduced Motion:** Respects `prefers-reduced-motion: reduce`, snapping immediately without spring or blur transitions when enabled.

---

## Project Structure

```text
.
├── index.html   # Self-contained production bundle (React, Framer Motion, Tailwind v4, SVG icons)
└── README.md    # Documentation and live preview links
```

`index.html` has **zero external dependencies** — no remote scripts, images, APIs, or webfonts are required.

---

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit:
- Light mode: `http://localhost:8000`
- Dark mode: `http://localhost:8000/?theme=dark`

---

## Credits

Design and animation concept from the **Meniscus Liquid Tab Bar** component (`codeandchill` on 21st.dev).
