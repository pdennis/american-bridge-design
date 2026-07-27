# American Bridge — Design System

A portable brand/design reference. Attach or paste this file (and/or a screenshot of
`style-tile.html`) when asking Claude to design or build anything, so output matches
our house style. Distilled from **americanbridgepac.org** and **research-books.com**,
which share one design system.

---

## 1. Personality

Serious but not stiff; **editorial, investigative, and civic**. Deep navy carries
authority and rigor; a warm cream "paper" background makes it feel like a research
document rather than a cold corporate site; a coral accent adds urgency and energy;
steel-blue signals everything interactive. Micro-interactions are subtly playful
(gentle lift, a light "shimmer" sweep on cards) — the seriousness is in the palette
and type, the life is in the motion.

Keywords: **authoritative · editorial · warm · investigative · confident · bold**

Avoid: cold clinical white backgrounds, thin/timid type, flat gray shadows, neon,
gradients other than the navy banner one.

---

## 2. Color

| Token | Hex | Use |
|---|---|---|
| Navy 900 | `#030427` | Deepest backgrounds / footers |
| **Navy 800 (primary)** | `#0b1640` | Brand dark, gradient start, dark headings, bold link text |
| Navy 600 | `#1e4d7f` | Links, gradient end, section-heading text |
| **Steel 500 (interactive)** | `#509ab6` | Hover states, borders, list markers, focus |
| **Coral 500 (accent)** | `#e06656` | Highlight headings, underlines, quotes, alerts |
| Cyan 300 | `#82e2f7` | Rare highlight only |
| **Cream 100 (page bg)** | `#fff0e1` | Default page background — warm, never plain white |
| Paper 50 | `#fff7f0` | Text/elements sitting on dark surfaces |
| White | `#ffffff` | Card surfaces (pop off the cream) |
| Tan 200 | `#e8dcd0` | Warm subtle dividers |
| Blue-gray 300 | `#b8c3c9` | Cool subtle borders (e.g. under h4) |
| Gray 600 | `#58595b` | Body text |

**Rules of thumb**
- Page background is **cream `#fff0e1`**, cards are **white**. This warm-paper-under-white-card
  contrast is the most recognizable part of the look.
- Navy for structure and authority; **coral for a single point of emphasis** per view
  (don't spread it). Steel-blue for anything the user can click/hover.
- Shadows are **color-tinted (navy or steel), never neutral gray.**

---

## 3. Typography

Two families only:

- **PT Serif, 700** → all headlines (h1–h3). Editorial, newspaper authority.
- **Josefin Sans, 400 / 700** (+ 400 italic) → body, UI, and minor headings (h4–h6).
  Geometric, tall, slightly retro/elegant.

Body: `16px`, line-height `1.6`, color Gray 600.

| Level | Font | Size | Treatment |
|---|---|---|---|
| **h1** | PT Serif 700 | 2rem | UPPERCASE, letter-spacing `.05em`, centered, **white text on navy gradient banner**, radius 6px, navy shadow |
| **h2** | PT Serif 700 | 1.3rem | Sentence case, **white text on solid coral `#e06656`** pill, radius 5px, coral shadow |
| **h3** | PT Serif 700 | 1.25rem | UPPERCASE, letter-spacing `.03em`, navy-600 text, **2px coral bottom-border** |
| **h4** | Josefin Sans 700 | 1.1rem | Gray text, thin blue-gray bottom-border |
| **h5 / h6** | Josefin Sans 700 | 1rem | Gray text, no rule |
| **body** | Josefin Sans 400 | 16px | line-height 1.6, gray |
| **links** | Josefin Sans 600 | — | Navy-600, underline grows on hover, turns steel-blue |

Headline hierarchy is expressed as much through **background/treatment** (navy banner →
coral pill → coral-underlined) as through size.

---

## 4. Signature components & motifs

- **Navy gradient banner heading (h1):** `linear-gradient(135deg,#0b1640,#1e4d7f)`,
  uppercase serif, centered, white text, 6px radius, `0 4px 12px rgba(11,22,64,.15)`.
- **Coral pill heading (h2):** solid coral background, white serif text, 5px radius.
- **Coral-underlined section heading (h3):** uppercase serif, `border-bottom:2px solid #e06656`.
- **Cards:** white surface, `2px solid #509ab6` steel border, 6px radius, navy-tinted
  shadow. On hover: **lift `translateY(-2px)`**, steel-tinted shadow grows, and a
  **skewed light "shimmer" sweeps left→right** across the card.
- **Blockquotes:** 2px coral border (heavier on the left).
- **List markers:** steel-blue.
- **Buttons:** rounded, hover = `brightness(110%)` + slight `scale`/`skew`/lift
  (a "bouncy" feel), active = slight scale-down.

---

## 5. Shape, elevation, motion

- **Radii:** 5–6px everywhere. Soft, not sharp; not fully pill except tags.
- **Shadows (always tinted):**
  - card `0 2px 6px rgba(11,22,64,.10)`
  - card hover `0 6px 16px rgba(80,154,182,.35)`
  - navy banner `0 4px 12px rgba(11,22,64,.15)`
  - coral heading `0 2px 8px rgba(224,102,86,.15)`
- **Motion:** base transitions `.2s–.3s ease`; hover lift `translateY(-2px)`; shimmer
  sweep `~.6s`. Buttons get a playful scale/skew. Keep it subtle — one accent motion
  per element.

---

## 6. Layout

- Content column ~`1100px` max, generous side padding (`3–5%`), centered.
- Comfortable vertical rhythm: headings get `~24–32px` top margin, `12–24px` bottom.
- Cream page → white cards → tinted shadow = the default page scaffold.

---

## 7. Machine-readable tokens

See **`tokens.css`** for CSS custom properties (colors, type, radii, shadows,
gradient, motion) ready to import. See **`style-tile.html`** for a rendered visual
of every element above — open it in a browser, or screenshot it and attach the image
to Claude for a visual reference.
