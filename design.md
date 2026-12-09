# Arcscale Labs — Design System (v3)

> An engineer's notebook under open sky. Paper-white canvas, near-black ink, hairline rules and mono stamps, with one soft blue sky band at the top and one blue accent for the instruments.

**Brand:** Arcscale Labs
**Tagline:** Building systems of the Future, Today
**Audience:** Enterprise buyers looking for a custom AI partner; students and parents for Klui
**Theme:** Light, light mode only
**Density:** Compact type, generous space between sections
**Base unit:** 4px

This file is the single source of truth for v3. It replaces the dark "instrument panel in orbit" system from v2. It merges two references:

- **Engineering monochrome** (Vercel-style): near-black ink on paper white, hairline ring borders, Geist Sans and Geist Mono, mono uppercase eyebrows, terminal panels as product proof, and no decorative colour.
- **Clinical sky** (Letters-style): a full-bleed sky gradient hero, near-black pill CTAs, generously padded rounded cards, very soft blue-tinted elevation, centered section intros, and one blue accent kept for icons and micro-graphics.

The idea: the v2 site lived in space. v3 comes down into daylight. The sky band at the top is the only atmospheric moment, and everything below it is precise paper and ink.

---

## Intent

Arcscale builds AI systems that run in production for enterprises, plus Klui for students. The site should feel calm, exact and trustworthy, like a well-made instrument on a clean desk. Quality shows up as restraint: the monochrome does the work, and blue appears only where something is measured, live or confirmed.

The system does not shout. Headlines are weight 500, never bold. Structure comes from 1px hairlines. Depth is a ring plus a very soft, wide, blue-tinted shadow, and never a hard drop shadow. Product proof (sensor traces, agent logs, CRM scores, Klui screens) appears as small UI mockups inside cards, not as photography.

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
| Atmos | `0 0 0 1px rgba(0,0,0,0.06), 0 17px 37px rgba(16,55,132,0.03), 0 67px 67px rgba(16,55,132,0.03), 0 150px 90px rgba(16,55,132,0.02)` | `--shadow-atmos` | Feature cards, the hero showcase, the Klui panel |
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
- Centre: `Klui`, `Enterprise`, `Track record`, `Contact`. Geist 14px/500, 24px gaps. Hover: underline at 2px offset.
- Right: one filled pill `Get in touch`. Over the sky it is a white pill with Ink text, and when scrolled an Ink pill with white text.
- Mobile: wordmark plus a 40px round icon button that opens a full-width white sheet with links at 20px.

### Hero

- Full-bleed sky gradient, about 88vh, with content centred in the column.
- Optional mono eyebrow in white at 80% opacity, for example `AI SYSTEMS · UAE`.
- Tagline at `display`, white, centred, two lines: **Building systems / of the Future, Today.**
- Subtext at body-lg, white, max-width 520px, centred.
- CTAs: white filled pill (`Explore our work`) plus a ghost pill with a white 1px ring (`Get in touch`).
- A **hero showcase** card (White, `--radius-panel`, `--shadow-atmos`) sits centred below the CTAs and overlaps the bottom of the sky band, so it bridges sky and paper. Inside it is a small composed product mockup, such as a sensor trace plus agent log. No photography and no 3D.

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

Centred stack with max-width 720px: eyebrow, then `heading` or `heading-lg` in Ink, then an optional 18px Charcoal line. One word or number may be Signal Blue when the heading is 28px or more, for example "Three systems. Built to run in **production**."

### Feature card

- White, `--radius-card`, `--shadow-atmos`, 40–48px padding.
- Top: chip with a blue icon. Then `heading-sm` in Ink, then 16px body in Charcoal.
- Bottom: a nested product mockup (Mist well or White panel, `--radius-md`, `--shadow-ring`) as evidence of the system.
- Grid: 3-up for the three enterprise systems on desktop, 2-up on tablet, 1-up on mobile. Content is left-aligned inside cards even though the section intro is centred.

### Spec list (inside cards)

Rows of key and value separated by Hairline rules. Keys are Mono 11px uppercase Stone (`READS`, `DELIVERS`, `OUTCOME`) and values are 14px Charcoal. Use it for the "Reads / Delivers / Outcome" breakdown.

### Trace panel (terminal)

The product demo for agentic workflows. White or Mist, `--radius-md`, `--shadow-ring`, 16px padding, Geist Mono 12–13px Ink.
- Prompt lines start with `›` in Ink.
- Completed steps start with `✓` in Signal Blue.
- Timestamps and durations are right-aligned in Graphite.
- An optional header bar holds three 8px Rule dots and a mono filename.

### Signal mockups

Small, honest UI fragments that each show one system:
- **Machine intelligence:** a sensor waveform in Signal Blue on White with a Graphite baseline grid, and an anomaly window highlighted in Sky Tint with a mono label.
- **AI-native CRM:** account rows with an intent score bar in Signal Blue and a "next best move" line in Charcoal.
- **Agentic workflows:** the trace panel.
- **Klui:** a flashcard or quiz card with a 12px radius and a blue ✓ on the correct answer.

Stroke 1.5px. Blue is the only colour.

### Inverted card

Ink `#171717` fill, white heading, `#a8a8a8` body, `--radius-card`, 40–48px padding. Use it **once per page** as punctuation, for example the "Custom systems: if you can describe it, we can build it" block. Its CTA is a White pill.

### Track record list

A single White card containing a ledger. Each row has a status chip, the project name in 16px/500 Ink, and a one-line description in Charcoal, with Hairline rules between rows. On desktop the columns are status · name · description; on mobile they stack.

### Stats

Value in Geist 28–44px/500 Ink with tight tracking, and the label in Mono 11px uppercase Stone below. Example: `10K+` / `MESSAGES IN BETA`.

### Inputs (contact)

White, `--radius-md`, Rule 1px border, 12px × 14px padding, 15px Ink text, Graphite placeholder. Focus: border turns Ink plus a 3px Sky Tint ring.

### Footer

Paper, 1px Hairline on top, 80px vertical padding. Left: wordmark plus tagline in Stone. Columns with Mono 11px uppercase Stone headers and 14px Charcoal links that turn Ink on hover. Bottom row: `© 2026 Arcscale Labs` in caption Stone.

---

## Page rhythm (homepage)

1. **Sky.** Nav over the hero gradient, centred tagline, two pills, and the showcase card overlapping into paper.
2. **Enterprise.** Centred intro, then three feature cards (machine intelligence, AI-native CRM, agentic workflows), each with its signal mockup and spec list.
3. **Track record.** Ledger card with status chips.
4. **Klui.** Two-column split: copy, features list with blue ✓ marks, stats and a `Visit klui.ai ↗` pill on the left; the Klui mockup in an Atmos card on the right.
5. **Custom systems.** The one inverted Ink card.
6. **Contact.** Centred intro, email links, filled pill.
7. **Footer.**

Sections are separated by 96–120px of paper, with no dividers or background changes.

---

## Iconography and imagery

- Line icons only: 1.5px stroke, 16–24px, round caps. Signal Blue on cards and chips, Ink in nav and buttons. Never filled and never multicolour.
- Imagery is product UI: mockups, traces, waveforms, cards. No photography, no 3D renders and no stock art.
- The sky gradient is the only atmospheric image on the site.
- The Arcscale wordmark is the only brand ornament. It is pure Carbon (white on the sky), with no outline or effect.

---

## Motion

Calm and precise.

- Reveal on scroll: fade plus 12px rise, 500–700ms, `cubic-bezier(0.16, 1, 0.3, 1)`, staggered 60ms, once per element.
- Hero showcase: rises 24px on load, 900ms.
- Mockups can feel live: the waveform draws in once, trace lines type in one at a time (40ms per line), and the intent bar fills. Each plays once when it comes into view, never on a loop.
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

## Don't

- Don't use the sky gradient anywhere except the hero.
- Don't add dark sections. The inverted card is the only dark surface, and it appears once.
- Don't use blue for buttons, links, large fills or body text.
- Don't bold headlines (600 or more), and don't set display line-height above 1.0.
- Don't use grey or hard drop shadows. Use the ring, or the ring plus the atmospheric shadow.
- Don't use square buttons or fully round cards.
- Don't use Geist Mono for headings or paragraphs, or Geist Sans for labels and code.
- Don't introduce other accent colours, gradients, glass effects or stock imagery.

---

## Agent implementation notes

1. Put tokens first in `src/styles.css` as the custom properties below. Don't add unused colours "for later".
2. Load Geist and Geist Mono from Google Fonts and remove IBM Plex Mono and Instrument Serif.
3. The v2 Three.js/WebGL scenes (starfield, forge, ASCII) do not fit v3. Replace them with lightweight SVG/CSS mockups unless one is deliberately reworked into a light-theme signal mockup.
4. The copy and content from v2 (enterprise systems, track record, Klui, contact emails) carry over, and only the visual system changes.
5. If a choice isn't covered here, prefer less colour, more space and a hairline.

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
