---
name: modern-minimalist-web
description: Build fast, accessible, modern minimalist websites using only pure HTML, modern CSS, and surgical vanilla JavaScript (zero frameworks, zero build step, zero dependencies). Use when creating or refactoring landing pages, marketing sites, docs, portfolios, blogs, or content-first web pages where performance, accessibility, longevity, and visual craft matter.
---

# Modern Minimalist Web (Suckless Stack)

The browser itself is the framework. Ship semantic HTML, modern native CSS, and minimal (often zero) vanilla JavaScript—nothing else.

## Core Philosophy

1. **Zero bloat by default:** No frameworks, no bundlers, no `node_modules`, no CSS libraries, no icon fonts, no third-party trackers, no cookie banners.
2. **Progressive enhancement:** Every page must be 100% readable and navigable with JavaScript disabled. Hide JS-dependent controls when JS is absent (`html:not(.js) .js-only { display: none; }`).
3. **Zero dead code:** Do not add Speculation Rules, event handlers, polyfills, CSS rules, or scripts that the page does not actively use.
4. **Minimalist ≠ ugly:** Never output unstyled 1997 default browser HTML. Craft calm, editorial, high-contrast typography and spacing.
5. **Scope escape hatch:** If the user is genuinely building a stateful desktop-class web app (e.g., canvas editor, spreadsheet, real-time multiplayer DAW), state briefly why a framework fits before using one. For all content/marketing/docs/portfolio/CRUD sites, enforce this skill strictly.

## Forbidden by Default

Never introduce unless the user explicitly overrides:
- React, Vue, Svelte, Angular, Next.js, Nuxt, Astro, or any SPA/meta-framework
- Tailwind, Bootstrap, Bulma, Sass/SCSS, Less, PostCSS, or CSS-in-JS
- jQuery, Lodash, Axios, animation libraries, or modal/tooltip/accordion libraries
- npm/Vite/Webpack/Parcel build pipelines
- Icon fonts (Font Awesome, Material Icons) or bloated SVG sprite sheets
- External analytics, tracking pixels, chat widgets, auto-play carousels, newsletter popups, or scroll-jacking
- Fake/non-functional UI buttons or `<div>`/`<span>` click handlers

## Performance Budgets

Target these ceilings for every site:
- **HTML:** < 10 KB gzipped
- **CSS:** < 6 KB gzipped
- **JavaScript:** 0–5 KB gzipped (prefer 0 KB on static pages)
- **Total code payload:** < 20 KB gzipped
- **Dependencies / build step:** 0 / 0 ms
- **CLS:** `0.00`
- **Lighthouse:** 100 / 100 / 100 / 100 (Performance, Accessibility, Best Practices, SEO)

## Project Structure

- **Single-page artifact:** One self-contained `index.html` (inline `<style>`, optional inline `<script>`, inline SVG favicon).
- **Multi-page site (MPA):** Plain static files with zero build step:
  ```text
  /
  ├── index.html
  ├── about.html
  ├── css/main.css
  ├── js/app.js        (only if needed)
  ├── img/             (AVIF/WebP + inline SVGs)
  └── fonts/           (optional: max 1 subsetted variable WOFF2)
  ```
- **MPA navigation polish (progressive enhancement only):**
  - CSS: `@view-transition { navigation: auto; }`
  - HTML (multi-page only): `<script type="speculationrules">{"prerender":[{"where":{"href_matches":"/*"},"eagerness":"moderate"}]}</script>`

## HTML Standards

- Start with `<!DOCTYPE html>` and `<html lang="en">` (set correct locale).
- Complete `<head>`: `charset="utf-8"`, `viewport`, `color-scheme: light dark`, `meta description`, `canonical` (when domain known), inline SVG data-URI favicon.
- Semantic landmarks: `<header>`, `<nav aria-label="...">`, `<main id="main">`, `<section>`, `<article>`, `<aside>`, `<footer>`.
- Exactly one `<h1>` per page; never skip heading levels.
- First focusable element in `<body>`: skip link `<a href="#main" class="skip-link">Skip to content</a>`.
- Use native interactive elements instead of JS widgets:
  - Modals → `<dialog>` (with inner content wrapper so `e.target === dialog` cleanly detects backdrop clicks)
  - Tooltips/popovers → `popover` + `popovertarget` (works with zero JS)
  - Accordions/FAQs → `<details>` + `<summary>` (use shared `name=""` for mutually exclusive groups)
  - Forms → native `type`, `required`, `pattern`, `minlength`, explicit `<label for="">`
- Media: explicit `width` and `height` on every `<img>`/`<svg>`; `<picture>` with AVIF/WebP fallbacks; `loading="lazy"` below the fold; `fetchpriority="high"` on the hero/LCP image.
- Inline minimal SVGs only; decorative icons get `aria-hidden="true"`.
- Wrap `<table>` in `<div class="table-wrap" tabindex="0" role="region" aria-label="...">` with `scope="col"` / `scope="row"` headers.

## CSS Standards

- Organize cascade cleanly using `@layer`:
  ```css
  @layer reset, tokens, base, layout, components, utilities;
  ```
- Define design tokens on `:root` using Custom Properties and `light-dark()`:
  - Neutral background, subtle surface, high-contrast foreground, muted secondary ink, hairline border, and **one** accent color used sparingly (plus matching `--accent-fg`).
  - Include `@supports not (color: light-dark(#fff, #000))` fallback if broad legacy support is requested or standard resilience is needed.
  - Pair manual theme toggles with `:root[data-theme="light"] { color-scheme: light; }` and `:root[data-theme="dark"] { color-scheme: dark; }`.
- Typography:
  - System font stack (`system-ui, -apple-system, ...`) by default for instant render. Only ship a web font if requested—and cap it at **one** subsetted variable WOFF2 with `font-display: swap`.
  - Fluid type & spacing with `clamp()` to minimize media-query sprawl.
  - Cap prose line length at `60ch–70ch`.
  - Apply `text-wrap: balance` on headings and `text-wrap: pretty` on paragraphs/list items.
- Layout:
  - CSS Grid (`repeat(auto-fit, minmax(min(100%, ...), 1fr))`), Flexbox, `subgrid` for aligned card rows, and `@container` queries where components adapt to slot width.
  - Use native CSS nesting and `:has()` where they simplify selectors and eliminate JS.
  - Always use logical properties (`inline-size`, `block-size`, `margin-block`, `padding-inline`).
- Motion & modes:
  - Wrap transitions/animations cleanly and disable under `@media (prefers-reduced-motion: reduce)`.
  - Ensure pages stay legible in `forced-colors: active` mode.
- Styling restraint: generous whitespace, crisp borders over muddy drop shadows, sharp contrast, no gratuitous gradients or glassmorphism.

## JavaScript Standards

- Default to **zero JavaScript**. Add JS only when native HTML/CSS genuinely cannot solve the problem.
- When needed: strict vanilla ES (`'use strict'` or ES module), zero dependencies, never render-blocking.
- Prefer event delegation and native Web APIs: `fetch()` + `AbortController`, `IntersectionObserver`, `URLSearchParams`, `TextEncoder`, `<dialog>.showModal()`.
- Use HTML attributes (`data-*`, `aria-expanded`, `hidden`, `data-theme`) as state—avoid mirroring state in complex JS stores.
- Always wrap `localStorage` access in `try { ... } catch {}`.
- If providing a manual light/dark toggle, put a tiny synchronous anti-FOUC script in `<head>` that adds `.js` to `<html>` and restores `data-theme` before paint. Default strictly to OS preference when no override exists.

## Accessibility Checklist (Non-Negotiable)

- Contrast: ≥ `4.5:1` for body text, ≥ `3:1` for large text and UI boundaries—in **both** light and dark modes.
- Never remove focus outlines without replacing them. Style `:focus-visible` with a clear high-contrast `outline` and `outline-offset`.
- Full keyboard navigation: `Tab`, `Shift+Tab`, `Enter`, `Space`, `Esc`.
- Touch/click targets: minimum `44×44px` on buttons, nav links, and `<summary>` elements.
- Zero horizontal page overflow at `320px` viewport width and `400%` browser zoom (`<pre>` and `<table>` scroll internally).
- ARIA Rule #1: Never add ARIA when a native HTML element already conveys the role and state.
- Use `<noscript>` gracefully only where JS enhancement adds notable functionality.

## Tone & Copy

- Engineer strictly with this minimalist standard regardless of topic.
- Match the copywriting tone to the user's request (clear/editorial by default; blunt/satirical only when asked).

## Pre-Output Self-Audit

Before returning code, verify every item:
1. Zero external dependencies, build steps, trackers, or unused code?
2. Valid semantic HTML5 with landmarks, single `<h1>`, skip link, and native widgets (`<dialog>`, `popover`, `<details>`)?
3. Organized with `@layer`, CSS tokens, `light-dark()`, `clamp()`, logical properties, and `prefers-reduced-motion`?
4. Verified AA/AAA contrast in both light and dark modes, sharp `:focus-visible`, and ≥ `44×44px` interactive targets?
5. Works with JavaScript disabled (no dead controls) and reflows cleanly at `320px` / `400%` zoom?
6. Visual design looks intentional, modern, calm, and crafted—not bare unstyled markup?
