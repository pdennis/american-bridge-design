# American Bridge — Design Kit

A portable brand/design reference distilled from
[americanbridgepac.org](https://www.americanbridgepac.org/) and
[research-books.com](https://research-books.com/), which share one design system.
Made to hand to Claude (or any designer) so output matches the house style.

## Contents

| File | What it is |
|---|---|
| **[`DESIGN.md`](./DESIGN.md)** | The written system: personality, color rules, type scale, signature components |
| **[`tokens.css`](./tokens.css)** | Ready-to-import CSS custom properties (colors, fonts, radii, tinted shadows, gradient, motion) |
| **[`style-tile.html`](./style-tile.html)** | Live visual of every element — open in a browser, or screenshot to attach to Claude |

## The system at a glance

**Type:** PT Serif Bold (headlines) + Josefin Sans 400/700 (body & UI)

**Palette**

| | Hex | Role |
|---|---|---|
| Navy 800 | `#0b1640` | Primary / authority |
| Navy 600 | `#1e4d7f` | Links, gradient end |
| Steel 500 | `#509ab6` | Interactive / hover / borders |
| Coral 500 | `#e06656` | Accent / urgency |
| Cream 100 | `#fff0e1` | Page background (warm "paper") |
| Gray 600 | `#58595b` | Body text |

**Signatures:** navy gradient banner headings (uppercase serif) → coral "pill" H2 →
coral-underlined H3 · white cards on cream with steel borders, hover lift + shimmer
sweep · color-tinted shadows (never gray) · bouncy button micro-interactions.

## Use with Claude

Attach `DESIGN.md` and/or a screenshot of `style-tile.html`, or import `tokens.css`,
when asking Claude to design or build UI in this style.
