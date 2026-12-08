# DESIGN.md — Axel the Bat

Contract for the site's visual system. Plain HTML + one stylesheet + one script; no build step.

## 0. Research log

- **Web design 2026 (Figma, Sophie Evans, Envato):** restraint ("barely-there UI"), broken grids, kinetic type and tactile realism are in; generic AI imagery and scroll-jacking are out. The driver is that "clean and competent" became the generic default.
- **Design taste study (247 sites):** award-level pages use one dominant image, large type, few accents, asymmetric offsets and no ornament. Icon cards, gradients, pill badges and soft shadows correlate with weak pages.
- **Direction adopted:** editorial/quiet — one ground, one ink, one accent; the tool's own output (`finding`) is the hero material; no gradients, glass, glows or decorative rules.
- **Opener (2026 update):** a "waterline" first screen from the taste study's type-first family (seed 499375095, `type-only-statement`): two flat fields meeting at half height, the headline set twice and clipped to each field so the letters change colour exactly on the seam. Kept the brand palette and faces (`--keep palette,type`); the seam is measured to cut 50% of the second line at 320–1920px.

## 1. Tokens

```css
--bg: #eae9e6;        --surface: #e1e0dc;   --surface-2: #d3d2cd;
--ink: #1c1b19;       --muted: #4e4c47;     --faint: #656359;
--accent: #0b6b3b;    --accent-ink: #ffffff;
--sev-critical: #98201a; --sev-high: #844508;
--sev-medium: #635108;   --sev-low: #0b6b3b;
--step-small: 0.8125rem; --step-tag: 0.9375rem;
--step-body: 1.0625rem;  --step-lead: 1.3125rem;
--step-head: clamp(1.5rem, 1.15rem + 1.5vw, 2.125rem);
--step-display: clamp(2.75rem, 1.5rem + 4.2vw, 4.5rem);
--gutter: 32px;       --offset: 13%;
```

Severity colours are **data**, not decoration. They never carry meaning alone: the text label is always present.

## 2. Typography

One family for text (Switzer), one mono (IBM Plex Mono) **only inside real code blocks**. Two weights: 400 and 500. Display tracking -0.04em; no tracking on small text. Sentence case throughout. Body 17px / 1.5 line-height; measure 66–78ch.

## 3. Layout

- **Waterline opener** (`.waterline`, first screen, min-height `100svh`): `.wl-top` field is `--bg` over the top 50%, `.wl-bottom` is `--accent` over the bottom 50%. The masthead (`.wl-bar`) sits top-left wordmark and top-right Writing + one action. The headline (`.wl-head`) is centred; a half-line bottom margin on `.wl-inner` lifts the block so the seam cuts the middle of the second line. Full-bleed via `margin-inline: calc(-1 * var(--gutter))`, never `100vw`.
- `.page` holds the content; `.column` (66ch) and `.ledger` (78ch) start at 13% of the viewport from 900px up. Below that they go full width.
- `.band` breaks out to `100vw` and holds one row of three square, grayscale photos at desktop; one column on phones.
- Sections: 5rem top padding (6.5rem from 900px). No section shares its neighbour's composition.
- Footer: the wordmark returns at display size, full width.

## 4. Primitives

- **Finding** — the tool's output on a flat surface. Five label/value rows; severity is a coloured word plus text. Three findings selectable from `.finding-nav`.
- **Ledger row** — name, description, year; reused for works, posts and the rules table.
- **Rule table** — native `<table>`; rows are keyboard-selectable (`tabindex=0`, Enter/Space) and drive the detail panel and the hero finding. On phones the rows stack: rule ID, description, severity.
- **Buttons** — native `<button>` with `aria-pressed`; 44px minimum height; flat fill, 2px radius.

## 5. Motion

Transform and opacity only. One easing curve (`cubic-bezier(0.22, 0.61, 0.36, 1)`) for reveals; 420ms for the finding rows, staggered 70ms; 560ms for section reveals staggered 80ms. One slow drift on the wide photo. `prefers-reduced-motion: reduce` disables all travel and reveals.

## 6. Responsive

Breakpoints: 900px (offset columns), 760px (stacked header), 640px (gutter 20px, no offset), 620px (stacked ledger rows and rule table, single-column photo band).

## 7. Accessibility

One `h1` per page; heading levels in order; `lang="en"`; every image has `alt`; links have descriptive text; visible `:focus-visible` ring (2px, accent, 3px offset); `aria-hidden` on inactive findings; `aria-live="polite"` on the finding block. A skip link (`.skip`) to `#main` is the first focusable element (`main` has `id="main" tabindex="-1"`). The decorative second headline copy is a `div[aria-hidden]`, so the page keeps a single `h1`. All contrast pairs ≥ 4.5:1 (worst measured: faint on surface 4.57:1; waterline support and lower headline 5.44:1; action 6.6:1).

## 8. Accepted debt / not validated

- No dark theme: the system is explicitly light-only (`color-scheme: light`).
- No automated Lighthouse run; contrast and behaviour were measured in the browser, not audited with Lighthouse.
- No human or vision-model visual critique of the screenshots: the visual evaluation was geometric and programmatic (seam position, overflow, contrast, overlap) in the real browser. Screenshots were captured but not judged by eye.
- Image credits live in `assets/credits.json` and on the page; no image is presented as the author's own work.
