---
name: design-system-extract
description: Extract design tokens (color, typography, spacing, radii, shadow) from a brand, codebase, or screenshots and emit a structured tokens file. Use when design work must match an existing visual language.
---

# Design System Extract: Pull Tokens from Sources

Extract design tokens (color, typography, spacing, radii, shadow) from a brand reference, codebase, or screenshots, and emit a structured tokens file. Use this when starting design work that should match an existing visual language. Once tokens exist, future designs reference them — keeping the system consistent without re-asking the user for values. The shared first-pass standard for hierarchy, typography, color roles, forms, surfaces, navigation, tables, and responsive behavior lives in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); use it to judge which roles and values the token system must provide so later designs can apply it on the first pass.

## Phase 1: Identify sources

The user may provide a codebase (read theme files: `theme.ts`, `tokens.css`, `_variables.scss`, `tailwind.config.js`, design system source), a live site or screenshots, a brand guide (PDF, Figma, doc), or an existing UI kit project. If unspecified, ask — invented tokens defeat the point.

## Phase 2: Extract by category

Capture concrete values from the source — never guess. Extract the roles later designs need to build correctly against [UX-GUIDELINES.md](../../../UX-GUIDELINES.md): text and icon roles, verified foreground/background pairs, heading weights, reading measure, control heights, table rules, and focus/selection treatments — not only raw color and size values.

### Colors

- **Brand primary and accent** (with dark/light variants where defined)
- **Semantic** — success, warning, error, info (plus their light backgrounds where defined)
- **Neutral scale** — typically 9–11 steps from near-white to near-black, consistent tone (warm / cool / neutral). Record explicit roles (primary text, secondary text, icons, borders) and whether grays are solid tokens or opacity-derived. Flag opacity-derived grays and mixed gray families as inconsistencies — the same opacity looks different on different backgrounds. Note the neutral tone's relationship to the brand hue (cool brands can carry subtly blue-saturated grays; warm brands usually need truer neutrals).
- **Surfaces** — background, foreground, card, overlay, border

For each: the hex (or oklch) value, its name in the source, and its documented usage. Flag inconsistencies — multiple slightly different blues, neutrals on different tones — as findings for the user. Don't silently merge them; the inconsistency itself is information. Check every foreground/background pair used for text, links, status, and alerts; record contrast-safe variants (darkened/shifted brand colors, or light-tinted backgrounds with dark text for hard hues like orange, yellow, and green). Note the selected-tab accent discipline, and if the brand primary is a warning-like yellow/red, record the dark neutral token used for primary actions.

### Typography

- **Families** — sans, serif, mono, with full fallback stacks
- **Sizes** — the actual scale in use, not a generic one; flag any size below 14px as a legibility violation and record the floor for body, dense copy, labels, and metadata
- **Weights** — only those actually loaded; note that swapping families requires retuning size/weight because fonts are not transferable. Record the heading weight ladder (page title, section title, item title, description) and whether a large page title uses normal weight; flag every heading at the same weight or section titles competing with content titles.
- **Line heights** — at minimum tight (~1.1) for headlines, normal (~1.5) for body, loose (~1.7) for long-form
- **Reading measure** — the target line length for body copy (roughly 70–80 characters) and container max widths (application shells commonly ~960–1024px)
- **Letter spacing** — usually only matters for all-caps labels
- **Named text styles** ("Heading 1", "Body Large", "Caption") if the source defines them
- **System-font exceptions** — if the product deliberately uses a system stack for an internal or performance-sensitive app instead of the brand webfont, record that decision and its rationale rather than treating it as an accident

### Spacing

The actual scale in use (common bases: 4px or 8px, typically running to 64–128px). If the source has separate scales for inset / inline / block / between-components, capture all of them. Note that spacing should scale with type size: if base type rises from 14px to 16px, padding, margins, line height, and control heights rise with it. Capture form control heights (commonly 40–48px) and border width conventions (e.g., 2px borders softened in color to avoid heaviness).

### Radii and shadows

Corner-radius values (typically 3–5 distinct: `0 / 4 / 8 / 12 / 9999`) and the elevation scale with full CSS values (offset, blur, spread, color, opacity). Natural-looking card shadows often layer two shadows: a wider, softer/saturated blur plus a shorter, darker contact shadow. Flag containers that stack borders, shadows, and background shifts when one separation mechanism would do.

### Other tokens, if present

Z-index scale, animation durations and easings, breakpoints, container widths, reading measure, form control heights, and rule/border styles.

## Phase 3: Emit the tokens file

Write a `tokens.css` — or match the source's format and naming convention (`tokens.ts` with typed exports, `tokens.json`, a Tailwind config extension). Group by category with clear names:

```css
:root {
  /* Brand */
  --color-primary: #...;   --color-accent: #...;
  /* Semantic */
  --color-success: #...;   --color-error: #...;
  /* Neutrals */
  --color-gray-50: #...;   /* … through --color-gray-900 */
  /* Surfaces */
  --color-bg: #...;   --color-surface: #...;   --color-border: #...;

  --font-sans: "...", -apple-system, sans-serif;
  --text-base: 16px;       /* full size scale as found */
  --weight-regular: 400;   /* only loaded weights */
  --leading-normal: 1.5;

  --space-1: 4px;          /* full spacing scale as found */
  --radius-md: 8px;
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

## Phase 4: Document findings

Summarize: **sources used**; **categories extracted**; **gaps** — token sets the source doesn't define (these are the user's decisions to make; don't fill them silently); **inconsistencies** — near-duplicate values, opacity-derived grays, mixed neutral tones, or off-scale outliers worth consolidating; **contrast findings** — sampled brand/semantic colors that fail in their actual roles and the accessible variants chosen; **recommended next steps** — typically review the file with the user, then use it in subsequent designs.
