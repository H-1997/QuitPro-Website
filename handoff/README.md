# QuitPro — Website Source (Developer Handoff)

A marketing website for QuitPro, a 7-day guided nicotine-freedom course.

## Tech stack

- **Plain static HTML, CSS, and vanilla JavaScript.** No framework, no bundler, **no build/compile step.**
- All CSS and JS is either inline in each `.html` file or in the shared stylesheet `assets/qp-tokens.css`.
- Fonts (Manrope + Inter) are loaded from Google Fonts via an `@import` at the top of `assets/qp-tokens.css` — an internet connection is required for fonts, or you can self-host them (see "Fonts" below).

## How to run / preview

It's a static site, so any of these work:

1. **Simplest:** double-click `index.html` to open it in a browser.
2. **Local server** (recommended, so relative links behave exactly like production):
   ```bash
   # from inside this folder
   python3 -m http.server 8000
   # then open http://localhost:8000
   ```
   or with Node: `npx serve .`
3. **Deploy:** upload the whole folder to any static host (Netlify, Vercel, GitHub Pages, S3/CloudFront, nginx, Apache, etc.). No server-side runtime needed.

## File structure

```
handoff/
├── index.html          ← Home / landing page (entry point)
├── blog.html           ← Blog index / listing page
├── Blog Article.html   ← Example article template
├── assets/
│   ├── qp-tokens.css    ← Shared design system (colors, type, spacing, components)
│   └── app-home.png     ← App screenshot used in the "Inside the app" section
└── README.md
```

> **Note on filenames with spaces:** `Blog Article.html` contains a space (it's referenced that way throughout the code). It works as-is, but if you prefer clean URLs you may want to rename it to `blog-article.html` and update the matching links in `index.html`, `blog.html`, and `Blog Article.html`.

## Design system

`assets/qp-tokens.css` is the single source of truth for the visual language — CSS custom properties (`--qp-*`) for the green/warm-neutral palette, the Manrope/Inter type scale, radii, spacing, and shadows, plus a set of reusable component classes (`.qp-btn`, `.qp-card`, `.qp-chip`, etc.). Reuse these tokens when building new pages so everything stays consistent.

## Responsive / mobile

The pages are fully responsive with mobile-optimized breakpoints at **960px, 720px, and 640px**, including a full-screen nav overlay, touch-sized tap targets (≥44–56px), a 2×2 stat grid, and a left-rail timeline. Test at ~390px width to see the mobile layout.

## Pages still to be built (links that currently 404)

The following are linked from the existing pages but **do not exist yet** — they're placeholders for the dev to build:

- `blog/recovery-timeline.html`
- `blog/quit-hookah-guide.html`
- `blog/borrowed-beliefs.html`
- `blog/urge-vs-craving.html`
- `blog/anchor-statement.html`
- `blog/dopamine-cycle.html`
- `blog/social-pressure.html`
- `blog/iqos-myth.html`
- `blog/quit-hookah-india.html`
- `research.html`
- `support.html`

The "Get early access" / waitlist buttons currently point to an in-page `#waitlist` anchor — wire these up to your real signup form or email-capture endpoint.

## Fonts (optional self-hosting)

To remove the external Google Fonts dependency, download the Manrope (500/600/700/800) and Inter (400/500/600/700) families, host them in `assets/fonts/`, and replace the `@import` line at the top of `assets/qp-tokens.css` with local `@font-face` rules.
