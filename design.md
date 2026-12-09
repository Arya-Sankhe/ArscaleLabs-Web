# Arcscale Labs — Design System (v3)

> An engineer's notebook under open sky. Paper-white canvas, near-black ink, hairline rules and mono stamps, one soft blue sky band at the top, and data moving through it as streams of light.

**Brand:** Arcscale Labs
**Tagline:** Data at the speed of light.
**Story and content:** see [direction.md](direction.md). This file covers visuals only.
**Audience:** Owners, plant managers and operations, finance and sales leaders at mid-to-large manufacturers
**Theme:** Light, light mode only
**Density:** Compact type, generous space between sections
**Base unit:** 4px

This file is the single source of truth for v3. It replaces the dark "instrument panel in orbit" system from v2. It merges two references:

- **Engineering monochrome** (Vercel-style): near-black ink on paper white, hairline ring borders, Geist Sans and Geist Mono, mono uppercase eyebrows, terminal panels as product proof, and no decorative colour.
- **Clinical sky** (Letters-style): a full-bleed sky gradient hero, near-black pill CTAs, generously padded rounded cards, very soft blue-tinted elevation, centered section intros, and one blue accent kept for icons and micro-graphics.

The idea: v3 is daylight. The sky band at the top is the one atmospheric moment, and everything below it is precise paper and ink. Through all of it, **data moves as light**: thin, fast streams with white-hot cores and blue glow that converge into one system. That single motif carries "Data at the speed of light", in the Three.js scenes and in the 2D UI alike.

v3 is built from scratch. No v2 code, scenes or animation is reused.

---

## Intent

Arcscale streams a company's scattered data (ERP, spreadsheets, shop floor, CRM and more) into one system where it can be searched, queried by AI and analysed as a whole. The site should feel calm, exact and fast, like a well-made instrument on a clean desk with light running through it. Quality shows up as restraint: the monochrome does the work, and blue and light appear only where data is moving, live or confirmed.

The system does not shout. Headlines are weight 500, never bold. Structure comes from 1px hairlines. Depth is a ring plus a very soft, wide, blue-tinted shadow, and never a hard drop shadow. Product proof (source fragments, unified tables, query answers, insight chains) appears as small UI mockups and as clay-white 3D scenes, never as photography.

---

## What we took from each reference

| From engineering monochrome | From clinical sky | Dropped |
|------|------|------|
| Paper `#fafafa` canvas with white `#ffffff` cards | Sky gradient hero band (hero only) | Spectrum and Solar gradients |
| Geist Sans + Geist Mono, mono uppercase eyebrows | Pill (9999px) buttons and chips | Terminal green: blue is the only accent |
| Hairline ring borders (`0 0 0 1px`) | 18px card radius, 40–48px card padding | Triangle glyph (it is another brand's mark) |
| Terminal/trace panel as product proof | Blue-tinted atmospheric shadow on feature cards | Open Runde and the handwriting face |
| Tight negative tracking on display type | Centered hero and section intros | Weight 600+ headlines |
| Inverted `#171717` card as punctuation (once per page) | One blue accent (`#2597d0`) for icons and micro-graphics | Alternating grey section bands |

**Forbidden in v3:** dark page sections, gradients outside the hero, chromatic buttons, bold display type, hard or grey drop shadows, glassmorphism, stock photography, purple "AI brain" art, multicolour icon sets.

---

## Palette philosophy

The field is **paper**. Hierarchy is **ink and grey**. The accent is **sky blue**, used in small amounts.

| Role | How it is used |
|------|------|
| Paper / canvas | About 95% of the page. Warm-neutral off-white, so it reads as paper rather than screen. |
| Ink and grey | All type, hairlines, filled CTAs and icons on neutral UI. |
| Sky | The hero band only: a vertical wash that fades into the paper canvas. |
| Signal blue | Icons, live dots, waveforms, chart strokes, ✓ checks, and at most one emphasised word or number in a large heading. |
| Light | Data streams and particles: a White/Photon core with a Signal Glow halo. This is the only place glow is allowed. |

If a colour is not in the token table, it is out.

---

## Tokens — Colours

### Neutrals (ink ladder)

| Name | Value | Token | Role |
|------|------|------|------|
| Paper | `#fafafa` | `--color-paper` | Page canvas, the default background for everything below the hero |
| White | `#ffffff` | `--color-white` | Cards, inputs, mockup surfaces, text on dark fills |
| Mist | `#f4f5f7` | `--color-mist` | Inset wells inside cards (code rows, mockup chrome, drop zones). Never a section band |
| Hairline | `#ebebeb` | `--color-hairline` | 1px borders, dividers, table rules |
| Rule | `#d9d9de` | `--color-rule` | Stronger borders: inputs, dashed drop zones, ghost buttons on hover |
| Ash | `#c9c9c9` | `--color-ash` | Disabled text, decorative glyphs |
| Graphite | `#8f8f8f` | `--color-graphite` | Non-essential metadata only (fails 4.5:1, so never body copy) |
| Stone | `#666666` | `--color-stone` | Captions, helper text, eyebrows on cards (≈5.4:1 on paper) |
| Charcoal | `#4d4d4d` | `--color-charcoal` | Body copy, card descriptions (≈8:1 on paper) |
| Ink | `#171717` | `--color-ink` | Headings, primary text, filled buttons, inverted card |
| Carbon | `#000000` | `--color-carbon` | The Arcscale wordmark and logo only |

### Accent and atmosphere

| Name | Value | Token | Role |
|------|------|------|------|
| Signal Blue | `#2597d0` | `--color-signal` | Icon strokes, live dots, waveforms, chart lines, ✓ marks, one emphasised word or number in a heading of 28px or more |
| Signal Deep | `#1b6f9a` | `--color-signal-deep` | Blue that has to work as text below 24px (≈5.5:1 on white). Use sparingly, for example a status word in a chip |
| Sky Tint | `#e3eef8` | `--color-sky-tint` | Selected states, icon wells behind blue icons, highlight rows in mockups |
| Sky Deep | `#5b82ad` | `--color-sky-deep` | Top stop of the hero gradient |
| Sky Mid | `#8fb3d4` | `--color-sky-mid` | Middle stop of the hero gradient |
| Sky Pale | `#d3e3f1` | `--color-sky-pale` | Low stop of the hero gradient |
| Photon | `#ffffff` | `--color-photon` | Core of a light stream or particle. On the sky band, streams are mostly Photon |
| Signal Glow | `#7fc6ec` | `--color-signal-glow` | Halo and trail of light streams, the glow around the core lattice. Only in streams, particles and 3D emissives, never on UI |

**Sky gradient:** `linear-gradient(180deg, #5b82ad 0%, #8fb3d4 48%, #d3e3f1 78%, #fafafa 100%)` · `--gradient-sky`

The gradient ends on Paper, so the hero dissolves into the page with no edge or divider.

### Contrast rules

- White hero type sits in the top half of the sky band, where the background is darker than Sky Mid. Display type needs at least 3:1 and hero subtext at least 4.5:1. If the subtext fails, set it in Ink below the fold line of the gradient instead of dimming it.
- Signal Blue (`#2597d0`) is ≈3.4:1 on white. That is enough for icons and type of 24px or more. Smaller blue text uses Signal Deep.
- Links are Ink with an underline, never blue.

---

## Tokens — Typography

Two families, both free on Google Fonts. Geist Sans is for reading, and Geist Mono is for stamping. That split is the most recognisable rule in the system.

**Primary — Geist** · `--font-sans`
- Role: headlines, body, buttons, nav, chips
- Weights: 400 body, 500 headings and buttons. Never 600 or more on headings
- Features: `"ss01"`, `"calt" 0`
- Tracking: tight at display sizes (see the scale), −0.01em on body, normal at 14px and below
- Load: `https://fonts.googleapis.com/css2?family=Geist:wght@400..600&family=Geist+Mono:wght@400..600&display=swap`

**Secondary — Geist Mono** · `--font-mono`
- Role: eyebrows, metadata, section numbers, stats labels, terminal and trace panels, table keys
- Weights: 400, and 500 for eyebrows
- Uppercase 11–12px at +0.07em for labels. Sentence case 12–13px at normal tracking for code and logs
- Never used for headings or running body

### Type scale

| Role | Family | Size | Line height | Tracking | Weight | Token |
|------|------|------|------|------|------|------|
| eyebrow | Mono, uppercase | 11px | 1.5 | +0.07em | 500 | `--text-eyebrow` |
| caption | Sans | 13px | 1.54 | 0 | 400 | `--text-caption` |
| code | Mono | 13px | 1.6 | 0 | 400 | `--text-code` |
| body-sm | Sans | 14px | 1.43 | 0 | 400 | `--text-body-sm` |
| body | Sans | 16px | 1.5 | −0.01em | 400 | `--text-body` |
| body-lg | Sans | 18px | 1.45 | −0.01em | 400 | `--text-body-lg` |
| subheading | Sans | 20px | 1.35 | −0.02em | 500 | `--text-subheading` |
| heading-sm | Sans | 28px | 1.15 | −0.04em | 500 | `--text-heading-sm` |
| heading | Sans | 44px | 1.05 | −0.045em | 500 | `--text-heading` |
| heading-lg | Sans | 56px | 1.0 | −0.05em | 500 | `--text-heading-lg` |
| display | Sans | 80px | 0.95 | −0.055em | 500 | `--text-display` |

- `display` is reserved for the hero tagline. Section intros use `heading` or `heading-lg`.
- Running body never goes above 18px.
- Below 768px: display → 44px, heading-lg → 36px, heading → 32px, heading-sm → 24px. Relax tracking by about 0.01em at each step.
- Colours: headings Ink, body Charcoal, captions and eyebrows Stone. White only on the sky band and the inverted card.

---

## Tokens — Spacing, shape, elevation

### Spacing (4px grid)

`4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 48 · 56 · 64 · 80 · 96 · 120 · 160` → `--space-{n}`

### Layout

- **Page max-width:** 1200px
- **Gutter:** 24px desktop, 16px mobile. No horizontal scroll at any width
- **Section gap:** 96–120px (64px on mobile)
- **Card padding:** 40–48px for feature cards, 24px for standard cards, 16px for nested mockups
- **Element gap:** 12–16px. Card grid gap: 16–24px
- **Eyebrow → heading:** 12px. **Heading → body:** 16–20px

### Radius — "rounded shell, sharp instrument"

Outer containers and actions are soft (from the sky reference). Data inside them stays crisp (from the monochrome reference).

| Element | Value | Token |
|------|------|------|
| inline code, kbd, tiny badges | 4px | `--radius-xs` |
| icon wells, mockup rows, table cells | 8px | `--radius-sm` |
| inputs, drop zones, nested mockup panels, terminal panels | 12px | `--radius-md` |
| cards | 18px | `--radius-card` |
| hero showcase, large feature panels | 28px | `--radius-panel` |
| buttons, chips, nav pills, status tags | 9999px | `--radius-pill` |

Cards never go fully round, and buttons are never square.

### Elevation

Depth comes from the Paper → White value step plus a hairline ring. Feature cards add a wide shadow at very low opacity, tinted blue so it reads as atmosphere rather than grey.

| Name | Value | Token | Used on |
|------|------|------|------|
| Ring | `0 0 0 1px rgba(0,0,0,0.08)` | `--shadow-ring` | Every card, input and panel: the default border |
| Hairline | `0 0 0 1px #ebebeb` | `--shadow-hairline` | Ghost buttons, chips, quiet dividers |
| Atmos | `0 0 0 1px rgba(0,0,0,0.06), 0 17px 37px rgba(16,55,132,0.03), 0 67px 67px rgba(16,55,132,0.03), 0 150px 90px rgba(16,55,132,0.02)` | `--shadow-atmos` | Feature cards, query bar, answer cards, the hero laptop's 2D fallback |
| Press | `0 1px 2px rgba(36,36,40,0.10), 0 3px 3px rgba(36,36,40,0.09), 0 6px 4px rgba(36,36,40,0.05), 0 11px 4px rgba(36,36,40,0.01)` | `--shadow-press` | The filled Ink pill only |
| Signal | `0 1px 1px rgba(23,107,197,0.08), 0 3px 3px rgba(23,107,197,0.07)` | `--shadow-signal` | Small blue elements (live dot, play button) |

Never use a shadow with opacity above 0.1 on its own layer, and never a grey drop shadow on a card.

---

## Surfaces

| Level | Name | Value | Purpose |
|------|------|------|------|
| 0 | Sky | `--gradient-sky` | Hero band only, fading into Paper |
| 1 | Paper | `#fafafa` | Page canvas |
| 2 | White | `#ffffff` | Cards and panels, which sit one value step above the canvas |
| 3 | Mist | `#f4f5f7` | Wells inside cards |
| 4 | Ink | `#171717` | The single inverted card, filled CTAs |

There are no grey section bands and no dark sections. Rest between sections is empty paper and a wider gap.

---

## Components

### Top navigation

- 64px tall and sticky. Over the hero it is transparent with **white** wordmark and links. Once scrolled past the hero it becomes `rgba(250,250,250,0.8)` with `backdrop-filter: blur(20px)` and Ink text, with a Hairline bottom border appearing only in the scrolled state. Transition 200ms.
- Left: the Arcscale wordmark plus `LABS` (Carbon, or white over the sky).
- Centre: `How it works`, `Ask anything`, `Connectors`, `On-premise`, `Contact`. Geist 14px/500, 24px gaps. Hover: underline at 2px offset.
- Right: one filled pill `Book a walkthrough`. Over the sky it is a white pill with Ink text, and when scrolled an Ink pill with white text.
- Mobile: wordmark plus a 40px round icon button that opens a full-width white sheet with links at 20px.

### Hero

- Full-bleed sky gradient with content centred in the column. It is a pinned, scroll-driven stage (see **3D and light**).
- Mono eyebrow in white at 80% opacity: `ONE SYSTEM FOR ALL YOUR DATA`.
- Tagline at `display`, white, centred: **Data at the speed of light.**
- Subtext at body-lg, white, max-width 560px, centred.
- CTAs: white filled pill (`Book a data walkthrough`) plus a ghost pill with a white 1px ring (`See how it works`).
- Below the copy, the **3D laptop scene** fills the lower part of the band and overlaps into paper. A clay-white laptop is surrounded by floating source tiles, and light streams flow from each tile into its screen. The screen shows the product UI assembling: fragments, then a unified table, then a query, then an answer.

### Filled pill (primary action)

- Ink `#171717` fill, white text, Geist 14–15px/500, −0.01em, 9999px radius, 12px × 22px padding, `--shadow-press`.
- Optional trailing `↗` or `→`.
- Hover: fill goes to `#2a2a2a` and the arrow nudges 2px. No grow and no glow. Focus: 2px Signal Blue outline at 2px offset.
- One per viewport. On the sky band the fill inverts to White with Ink text.

### Ghost pill (secondary action)

Transparent, `--shadow-hairline` ring (Rule `#d9d9de` on hover), Charcoal text, Geist 14px/500, 9999px radius, 12px × 20px padding.

### Text link

Ink, underline with 1px thickness and 3px offset. Hover: underline goes to 2px. Never blue.

### Eyebrow

Geist Mono 11px/500, uppercase, +0.07em, Stone. Optionally prefixed by a section number (`01`) in Ink or a 6px Signal Blue dot for anything live. 12px above the heading it announces.

### Chip / tag

Pill, White fill, `--shadow-hairline`, 4–6px × 12px padding. 14px Signal Blue line icon plus a Geist 13px/500 label in Ink. Status chips (`Shipped`, `Active`, `Beta`) use a 6px dot: Signal Blue for live or active, Ink for shipped, Graphite for upcoming.

### Section intro

Centred stack with max-width 720px: eyebrow, then `heading` or `heading-lg` in Ink, then an optional 18px Charcoal line. One word or number may be Signal Blue when the heading is 28px or more, for example "Ask your whole **company** a question."

### Feature card

- White, `--radius-card`, `--shadow-atmos`, 40–48px padding.
- Top: chip with a blue icon. Then `heading-sm` in Ink, then 16px body in Charcoal.
- Bottom: a nested product mockup (Mist well or White panel, `--radius-md`, `--shadow-ring`) as evidence of the system.
- Grid: 3-up for the insight cards on desktop, 2-up on tablet, 1-up on mobile. Content is left-aligned inside cards even though the section intro is centred.

### Spec list (inside cards)

Rows of key and value separated by Hairline rules. Keys are Mono 11px uppercase Stone (`SOURCES`, `UPDATED`, `ROWS`) and values are 14px Charcoal. Use it for metadata on answer and insight cards.

### Trace panel (terminal)

Shows how an answer was built (which sources were read and joined). White or Mist, `--radius-md`, `--shadow-ring`, 16px padding, Geist Mono 12–13px Ink.
- Prompt lines start with `›` in Ink (`› reading ERP.orders`).
- Completed steps start with `✓` in Signal Blue.
- Timestamps and durations are right-aligned in Graphite.
- An optional header bar holds three 8px Rule dots and a mono filename.

### Source tile

The unit that represents one data source, in 2D and 3D alike. It is a White rounded block (`--radius-md`, `--shadow-ring`, or a 3D rounded box with the same proportions) with a 20px Signal Blue line icon, a Mono 11px uppercase Ink label (`ERP`, `CRM`, `SHOP FLOOR`, `EXCEL`, `LOGBOOKS`, `DOCS`) and an optional 6px live dot. Each source has a fixed icon, and the same icon is used everywhere on the site.

### Source fragment card

Used in the problem section. Each card is a small, realistic slice of one source: an Excel grid with a filename tab, an ERP order line, a machine downtime log, a CRM deal card or an email with an attachment. White, `--radius-md`, `--shadow-ring`, slightly rotated (±2–4°). Connectors between fragments are **dashed Rule lines that never meet**, which is the visual for "disconnected".

### Light stream (2D)

The 2D form of the motif for SVG and CSS sections. A 1.5px path with a moving dash of Signal Blue, whose head is a 4px Photon dot with a Signal Glow halo of 8–12px blur. Streams always flow **toward** the unified system, never away from it and never in loops. On paper they are Signal Blue, and on the sky band they are Photon.

### Unified table

The "after" state: one clean table whose rows carry small source chips showing where each field came from. White, `--radius-md`, Mono 12px headers in Stone, 14px cells in Ink, Hairline row rules. Joined values may get a Sky Tint highlight.

### Query bar

A pill-shaped White input (`--radius-pill`, `--shadow-atmos`), 56px tall, with a Signal Blue sparkle or search icon on the left, the typed question in 16–18px Ink, a blinking 1.5px Ink caret, and an Ink round submit button on the right.

### Answer card

The response to a query. White, `--radius-card`, `--shadow-atmos`, 24–32px padding. It has a one-sentence answer in 18px Ink, a small chart (Signal Blue line or bars on a Hairline grid), a row of source chips (`ERP · SHOP FLOOR · CRM`) and an optional collapsible trace panel.

### Insight chain

The argument for unifying data. A horizontal chain of source chips linked by a drawn 1.5px Signal Blue line with arrow heads (`SHOP FLOOR → ERP → CRM`), followed by the insight sentence in 16px Ink and a recommended action in a Mono 11px uppercase `ACTION` label with Charcoal text. The chain draws left to right on reveal.

### Speed comparison

Two rows. "Today" is a stepped row of Mist chips (`Export → Clean → Merge → Email → Wait`) above a long Graphite bar. "With Arcscale" is `Ask → Answer` above a short Signal Blue bar with a Photon head. Labels are in Mono.

### Connector tile

Grid cell: White, `--radius-md`, `--shadow-ring`, 24px padding, line icon and Mono category label. On hover the ring turns Rule and a short light stream pulses from the tile toward the central Arcscale tile. Name only products we actually support (see direction.md).

### Inverted card

Ink `#171717` fill, white heading, `#a8a8a8` body, `--radius-card`, 40–48px padding. Use it **once per page** as punctuation, for the on-premise section ("Your data never leaves your building"). Its CTA is a White pill.

### Stats

Value in Geist 28–44px/500 Ink with tight tracking, and the label in Mono 11px uppercase Stone below. Only use real numbers (see direction.md).

### Inputs (contact)

White, `--radius-md`, Rule 1px border, 12px × 14px padding, 15px Ink text, Graphite placeholder. Focus: border turns Ink plus a 3px Sky Tint ring.

### Footer

Paper, 1px Hairline on top, 80px vertical padding. Left: wordmark plus tagline in Stone. Columns with Mono 11px uppercase Stone headers and 14px Charcoal links that turn Ink on hover. Bottom row: `© 2026 Arcscale Labs` in caption Stone.

---

## Page rhythm (homepage)

Section order and copy are in [direction.md](direction.md) §5. Visually:

1. **Hero (sky, 3D pinned).** Laptop, source tiles and light streams.
2. **Problem (paper).** Scattered source fragment cards with broken dashed connectors.
3. **How it works (paper, 3D pinned).** Connect → Unify → Ask → Act around the core lattice.
4. **Ask anything (paper).** Query bar, answer card and trace panel.
5. **Insights (paper).** Three feature cards, each with an insight chain.
6. **Speed (paper).** Speed comparison.
7. **Connectors (paper).** Connector tile grid.
8. **On-premise (the one inverted card).** Full width.
9. **Contact, then footer.**

Sections are separated by 96–120px of paper, with no dividers or background changes. Pinned 3D sections get their own scroll length, and their copy panels follow the same type and card rules as everything else.

---

## Iconography and imagery

- Line icons only: 1.5px stroke, 16–24px, round caps. Signal Blue on cards and chips, Ink in nav and buttons. Never filled and never multicolour. One fixed icon per data source, used site-wide.
- Imagery is product UI and clay-white 3D: mockups, tables, answer cards and the Three.js scenes. No photography and no stock art.
- The sky gradient is the only atmospheric background on the site. Light streams are the only glow.
- The Arcscale wordmark is the only brand ornament. It is pure Carbon (white on the sky), with no outline or effect.

---

## 3D and light (Three.js)

The 3D scenes look like **a clay model on a bright day with light running through it**. They match the paper, ink and blue system. They are not a dark sci-fi render.

### Look

- **Materials:** objects (laptop, source tiles, the core's frame) are matte clay-white (`#f6f7f9` base, roughness 0.85–0.95, no metalness). Edges get a faint Ink outline or a rim of 0.06–0.1 opacity so forms read against white. No chrome, glass or reflective floors.
- **Lighting:** a soft key light from the upper left, a hemisphere fill tinted sky-to-paper (`#d3e3f1` → `#fafafa`) and soft contact shadows under objects (a blurred shadow plane at 0.08–0.12 opacity). The scene sits on the page background, with no visible floor or horizon line.
- **Light streams:** particles flowing along smooth curves, with a Photon core and Signal Glow halo via additive blending and a soft bloom only on stream layers. Streams thicken and brighten as they near their destination. Speed should feel fast but readable: a particle crosses a stream in 1.2–2s.
- **Colour:** only clay white, Ink lines, Photon, Signal Blue and Signal Glow. No other hue in any scene.
- **Type in 3D:** labels on source tiles and screen UI are rendered from real Geist / Geist Mono (SDF text or canvas textures) at crisp resolution, never as blurry bitmaps.
- **Camera:** a slow, eased dolly or orbit tied to scroll, with no snap cuts, at a field of view of 30–40° for a calm, product-shot feel. Subtle pointer parallax of 2° or less on desktop only.

### Scene objects

| Object | Form |
|------|------|
| **Laptop** | Clay-white, open at about 110° in three-quarter view. The screen is a live texture of the product UI in the design-system style (white UI, Ink type, blue accents), so it reads as the real product. |
| **Source tiles** | 3D versions of the Source tile component, floating with a gentle bob of 4–8px over about 4s, each with its icon and Mono label. |
| **Light streams** | Curved paths from each tile to the target (the laptop screen or the core), built from GPU particles. |
| **The core** | A crystalline lattice of points in an ordered grid, with clay-white points and Signal Blue at joins. Incoming particles settle into slots, link lines (1px Signal Blue) draw between matched records, and a query beam makes the relevant points flare. |
| **Insight cards** | Flat White cards (the Answer and Insight components as textures) that rise out of the core and turn toward the camera. |

### Rules

- One WebGL canvas for the whole page, with scenes as states on one scroll timeline.
- Every pinned scene has a DOM copy panel. Text is never rendered only in WebGL, so it stays accessible, selectable and indexable.
- Reduced motion or no WebGL means a static poster or SVG of each scene's final state, with the same layout.
- Performance comes first: a pixel-ratio cap, instancing or shader-driven particles, a paused render loop when off-screen, and a mobile tier with fewer particles and a shorter pin.

---

## Motion

Calm and precise.

Data moves **fast and directionally**. Everything else moves **calmly**. That contrast is how "speed of light" reads.

- Reveal on scroll: fade plus 12px rise, 500–700ms, `cubic-bezier(0.16, 1, 0.3, 1)`, staggered 60ms, once per element.
- Pinned 3D scenes are scrubbed by scroll position, smoothed so they follow the scroll without lag of more than about 100ms. Text panels cross-fade between beats.
- Light streams are the one continuous motion. They flow constantly while in view, always toward the unified system, at a slow idle speed that ramps up with scroll progress.
- Mockups feel live, playing once when they come into view: queries type at about 35ms per character, trace lines appear one at a time (40ms per line), charts draw, insight chains draw left to right, and fragments snap into the unified table.
- Hover: 150ms colour and underline changes. Arrows nudge 2px. No scale or glow.
- Nav background transition: 200ms.
- With `prefers-reduced-motion`, everything shows in its final state immediately.

---

## Do

- Keep the page paper-white below the hero. Let hairlines and the Paper → White step create structure.
- Use Ink pills for primary actions: one per viewport, never chromatic.
- Use Geist Mono for every label, number stamp, key and log line, and Geist Sans for everything people read.
- Set headings at weight 500 with tight negative tracking and line-height of 1.05 or less at 44px and above.
- Keep blue small: icons, dots, waveforms, ✓ marks and one word per heading at most.
- Centre the hero and section intros. Left-align content inside cards.
- Show the product inside cards as small, specific mockups.
- Make every light stream flow toward the unified system. Convergence is the story.
- Keep 3D scenes clay-white on light backgrounds, with light streams as the only glow.

## Don't

- Don't use the sky gradient anywhere except the hero.
- Don't add dark sections. The inverted card is the only dark surface, and it appears once.
- Don't use blue for buttons, links, large fills or body text.
- Don't bold headlines (600 or more), and don't set display line-height above 1.0.
- Don't use grey or hard drop shadows. Use the ring, or the ring plus the atmospheric shadow.
- Don't use square buttons or fully round cards.
- Don't use Geist Mono for headings or paragraphs, or Geist Sans for labels and code.
- Don't introduce other accent colours, gradients, glass effects or stock imagery.
- Don't make the 3D dark, metallic or neon. Don't add glow to anything that isn't a data stream.
- Don't put copy only inside WebGL.

---

## Agent implementation notes

1. **Start from scratch.** Delete the v2 `src/`, `index.html` and styles. Don't port, refactor or copy any v2 code or animation. Keep only the brand assets (wordmark, favicons, `public/` icons, `signature/`, `profile/`).
2. Put tokens first, as the custom properties below. Don't add unused colours "for later".
3. Load Geist and Geist Mono from Google Fonts.
4. All content comes from [direction.md](direction.md). None of the v2 copy (Klui, enterprise systems, track record) carries over.
5. Three.js stays and is central: build the hero and How-it-works scenes new, following **3D and light**.
6. If a choice isn't covered here, prefer less colour, more space and a hairline.

### CSS custom properties

```css
:root {
  /* Neutrals */
  --color-paper: #fafafa;
  --color-white: #ffffff;
  --color-mist: #f4f5f7;
  --color-hairline: #ebebeb;
  --color-rule: #d9d9de;
  --color-ash: #c9c9c9;
  --color-graphite: #8f8f8f;
  --color-stone: #666666;
  --color-charcoal: #4d4d4d;
  --color-ink: #171717;
  --color-carbon: #000000;

  /* Accent and atmosphere */
  --color-signal: #2597d0;
  --color-signal-deep: #1b6f9a;
  --color-sky-tint: #e3eef8;
  --color-sky-deep: #5b82ad;
  --color-sky-mid: #8fb3d4;
  --color-sky-pale: #d3e3f1;
  --gradient-sky: linear-gradient(180deg, #5b82ad 0%, #8fb3d4 48%, #d3e3f1 78%, #fafafa 100%);
  --color-photon: #ffffff;
  --color-signal-glow: #7fc6ec;
  --color-clay: #f6f7f9; /* 3D material base */

  /* Type */
  --font-sans: "Geist", ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-mono: "Geist Mono", ui-monospace, SFMono-Regular, Menlo, monospace;

  --text-eyebrow: 11px;     --leading-eyebrow: 1.5;     --tracking-eyebrow: 0.07em;
  --text-caption: 13px;     --leading-caption: 1.54;
  --text-code: 13px;        --leading-code: 1.6;
  --text-body-sm: 14px;     --leading-body-sm: 1.43;
  --text-body: 16px;        --leading-body: 1.5;        --tracking-body: -0.01em;
  --text-body-lg: 18px;     --leading-body-lg: 1.45;    --tracking-body-lg: -0.01em;
  --text-subheading: 20px;  --leading-subheading: 1.35; --tracking-subheading: -0.02em;
  --text-heading-sm: 28px;  --leading-heading-sm: 1.15; --tracking-heading-sm: -0.04em;
  --text-heading: 44px;     --leading-heading: 1.05;    --tracking-heading: -0.045em;
  --text-heading-lg: 56px;  --leading-heading-lg: 1;    --tracking-heading-lg: -0.05em;
  --text-display: 80px;     --leading-display: 0.95;    --tracking-display: -0.055em;

  --weight-regular: 400;
  --weight-medium: 500;

  /* Spacing */
  --space-4: 4px;   --space-8: 8px;   --space-12: 12px; --space-16: 16px;
  --space-20: 20px; --space-24: 24px; --space-32: 32px; --space-40: 40px;
  --space-48: 48px; --space-56: 56px; --space-64: 64px; --space-80: 80px;
  --space-96: 96px; --space-120: 120px; --space-160: 160px;

  /* Layout */
  --page-max: 1200px;
  --gutter: 24px;
  --nav-height: 64px;

  /* Radius */
  --radius-xs: 4px;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-card: 18px;
  --radius-panel: 28px;
  --radius-pill: 9999px;

  /* Elevation */
  --shadow-ring: 0 0 0 1px rgba(0, 0, 0, 0.08);
  --shadow-hairline: 0 0 0 1px #ebebeb;
  --shadow-atmos: 0 0 0 1px rgba(0, 0, 0, 0.06), 0 17px 37px rgba(16, 55, 132, 0.03),
    0 67px 67px rgba(16, 55, 132, 0.03), 0 150px 90px rgba(16, 55, 132, 0.02);
  --shadow-press: 0 1px 2px rgba(36, 36, 40, 0.1), 0 3px 3px rgba(36, 36, 40, 0.09),
    0 6px 4px rgba(36, 36, 40, 0.05), 0 11px 4px rgba(36, 36, 40, 0.01);
  --shadow-signal: 0 1px 1px rgba(23, 107, 197, 0.08), 0 3px 3px rgba(23, 107, 197, 0.07);

  /* Motion */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --dur-fast: 150ms;
  --dur-base: 200ms;
  --dur-reveal: 600ms;
}

@media (max-width: 767px) {
  :root {
    --gutter: 16px;
    --text-display: 44px;    --tracking-display: -0.045em;
    --text-heading-lg: 36px; --tracking-heading-lg: -0.04em;
    --text-heading: 32px;    --tracking-heading: -0.035em;
    --text-heading-sm: 24px; --tracking-heading-sm: -0.03em;
  }
}
```
