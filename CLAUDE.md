# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Static 4-page website for **Trenky** (boxerland-podpurny-web), deployed on Netlify.  
No build step — files are served directly as-is.

## Deployment

```bash
# Deploy to production
netlify deploy --dir=. --prod

# Preview deploy (without --prod)
netlify deploy --dir=.
```

Live URL: **https://trenky.netlify.app**  
Netlify site ID: `a15b07b0-9ee7-407f-866b-df9673d28741`  
GitHub repo: `isevcik/boxerland-podpurny-web`

After changes, commit and push — then run `netlify deploy --dir=. --prod`.

## Architecture

Pure HTML/CSS/JS — no framework, no bundler.

- **`css/style.css`** — all styles; uses CSS custom properties (`--color-primary`, `--color-bg`, etc.) defined in `:root` for easy theming
- **`js/main.js`** — shared across all pages: mobile nav toggle, active link highlight, contact form submit handler, scroll reveal via `IntersectionObserver`
- **`netlify.toml`** — security headers and cache-control rules for `/css/*` and `/js/*`

Each HTML page includes the same `<nav>` and `<footer>` manually (no templating). When editing nav/footer, update all 4 files: `index.html`, `about.html`, `services.html`, `contact.html`.

## Pages

| File | Title |
|------|-------|
| `index.html` | Domů — hero + 3 feature cards |
| `about.html` | O nás — story section + values cards |
| `services.html` | Služby — 6 service cards + CTA |
| `contact.html` | Kontakt — form + contact info cards |
