# The Cyber Resilience Corps

Public project website for **The Cyber Resilience Corps — Built Around the Cyberdeck**, part of *Dreams That Echo Across Eternity*.

A Cyber Resilience Corps built around a portable cyberdeck: transition-age foster youth and alumni (~18–26) are trained, mentored, and equipped as local cyber defenders — building and keeping their own offline-first AI hardware, learning defensive cybersecurity, delivering supervised cyber-hygiene clinics for community organizations, and following a career ladder into paid IT and cybersecurity work.

**Live site (once GitHub Pages is enabled):** https://cloudouz.github.io/cyber-resilience-corps/

## This repository

- `index.html` — the complete website, one self-contained file (no build step, no dependencies, works offline).
- `images/` — prototype photos (EXIF metadata stripped before upload):
  - `pelican-powered-cut.webp` — the cyberdeck powered on, hub at its sign-in screen (background removed — the deck floats on the page's Matrix rain)
  - `pelican-lockscreen-cut.webp` — the wired plate, closer view (background removed)
  - `hannibal-ubuntu.jpg` — Tier 1 desktop on Ubuntu, operator sign-in
  - Two photo slots remain in the Prototype section (`broker-pass.jpg`, `hailo-detection.jpg`) — drop a photo with that exact name into `images/` and ask Muse to swap the dashed slot for the photo, or replace the slot box with an `<img>` tag.
- `.nojekyll` — tells GitHub Pages to serve files as-is.
- `README.md` — this file.

## Publish on GitHub Pages

1. Create a **public** repository named `cyber-resilience-corps`.
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository root, and the whole `images/` folder (keep the folder name `images`).
3. Settings → Pages → **Deploy from a branch** → `main` / `/ (root)` → Save.
4. Wait ~1 minute; the site is live at the address above.

## Editing

Open `index.html` in the repository, click the pencil icon, make the change, and **Commit changes**. GitHub Pages rebuilds automatically within about a minute.

## Honesty note

The Status section of the site separates what is **built & proven** from what is **planned — not yet claimed**, and will be updated as milestones land. Full five-tier integration, the first cohort, and the partner co-design are Fellowship milestones, not completed results.

## Licence

Website content © the author. The Cyber Resilience Corps kit, curriculum, and documentation are intended for release under open licences as part of the project.
