# UNLOCKED 2600 — Creative Vault

A centralized content & production resource library for creative professionals.
Final project submission for **HUMCOM 1**, built with pure HTML5, modern CSS3, and
lightweight vanilla JavaScript — no frameworks, no build step.

**Live site:** `https://<your-username>.github.io/<repo-name>/` *(update after enabling GitHub Pages)*

Developed by Xander Dominic Canlas Tria · Advancing UN-SDG 9: Industry, Innovation and Infrastructure.

## Pages

| Page | Purpose |
|---|---|
| `index.html` | Landing page — hero, mission, and the three pillars of the Vault |
| `portfolio.html` | Previous works — three video features with poster frames |
| `vault.html` | Equipment inventory — cameras, vlog rigs, and audio gear |
| `resources.html` | Inspiration & audio libraries |

## File Structure

```
.
├── index.html
├── portfolio.html
├── resources.html
├── vault.html
├── css/
│   └── style.css        # Shared design system (tokens, layout, responsive, motion)
├── js/
│   └── main.js          # Accessible mobile navigation toggle
├── images/              # SVG placeholders (swap for real photos — see below)
├── videos/              # Add real .mp4 files here before deploying
├── .gitignore
└── README.md
```

## Design System

- **Fonts:** Fraunces (display) + Inter (body) via Google Fonts, with system fallbacks
- **Palette:** warm editorial beige / peach / terracotta, tuned for WCAG AA contrast
- **Responsive:** fluid `clamp()` type, breakpoints at 860px (hero stacks) and 720px (mobile menu)
- **Accessibility:** skip link, `aria-current="page"`, `:focus-visible` rings, `prefers-reduced-motion` support

## Swapping in Your Real Media

The pages currently ship with branded SVG placeholders so nothing looks broken.
To use your real photos, drop the `.jpg` files into `images/` and update these references:

| File to edit | Change |
|---|---|
| `css/style.css` (`.hero-graphic`) | `hero-placeholder.svg` → `hero-placeholder.jpg` |
| `vault.html` (3 `<img>` tags) | `canon-rp.svg`, `dji-osmo.svg`, `audio-gear.svg` → `.jpg` |
| `portfolio.html` (3 `poster` attributes) | `konektado-poster.svg`, `valencia-poster.svg`, `grad-poster.svg` → `.jpg` |

For videos, simply add these files — no code changes needed:

```
videos/konektado.mp4
videos/valencia.mp4
videos/civicademy.mp4
```

Keep filenames **all lowercase** — GitHub Pages servers are case-sensitive.

## Deploying to GitHub Pages

1. Create a GitHub repository and push this folder's contents to the `main` branch
   (all files must sit at the repository root, with `index.html` at the top level).
2. In the repo: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
3. Wait ~1 minute, then open `https://<your-username>.github.io/<repo-name>/`.
4. Click through all 4 pages and confirm images, fonts, and the mobile menu load.

All asset paths are relative, so the site works both locally and under a
`/repo-name/` project URL without modification.

## Local Preview

Open `index.html` directly in a browser, or serve the folder:

```
npx serve .
```
