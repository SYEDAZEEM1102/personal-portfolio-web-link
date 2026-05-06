# SyAz Portfolio

Editorial single-page portfolio for **Syed Azeem** — AI Researcher, Automation Builder, and Content Strategist.

## What's inside

A single self-contained `index.html`. No build step, no dependencies beyond Google Fonts (Fraunces, Inter).

**Sections:**
- **Hero** — sticky pill nav with scroll-spy, asymmetric layout with portrait + floating badges, 4-metric bar
- **What I Do** — three expandable pillars (AI Research & Content / Automation & Agentic Systems / Strategy & Production)
- **Career** — interactive split timeline (8 entries, 2009 → present); click any entry to swap the dark sticky detail card on the right
- **Case Studies** — 6 cards across two tabs (AI & Content / Ventures & Enterprise) with click-to-expand descriptions
- **AI Stack** — 6 categories of tools used daily
- **Education** — MBA, B.Com, AI Generalist Accelerator
- **Contact** — dark contact card with email, X, LinkedIn, location

**Design touches:** Fraunces serif headlines with hand-drawn SVG circle/underline emphasis, cream/coral palette, dark mode toggle (persisted to `localStorage`), hover lift on cards, pulsing availability dot, reveal-on-scroll via IntersectionObserver.

## Deploy to Netlify

**Drag-and-drop:** open https://app.netlify.com/drop and drag this folder.

**CLI:**
```bash
netlify deploy --dir="." --prod
```

**Git-connected (auto-deploy on push):**
1. Push this folder to a GitHub repo
2. https://app.netlify.com/start → Import from Git → select the repo
3. Build command: _(leave blank)_, Publish directory: `.`

## Customizing

All content lives at the top of the `<script>` block in `index.html`:
- `NAV_ITEMS`, `METRICS`, `PILLARS`, `TIMELINE`, `CASES`, `STACK`, `EDU`

To replace the "SA" portrait initials with a real photo, swap the `.portrait-initials` span inside the `.portrait` div with an `<img>`.

## Credits

Designed in [Claude Design](https://claude.ai/design); implemented as static HTML/CSS/JS for static hosting.
