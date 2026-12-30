---
name: frontend-aesthetic-direction
description: Establish and document a concrete aesthetic direction (typography, color, density, radius, component style, imagery, motion) when no existing brand or design system exists. Use before hi-fi work in a greenfield context.
---

# Frontend Aesthetic Direction: Commit to a Look When No Brand Exists

Establish an aesthetic direction (typography, color, density, mood, component style) when the user is designing without an existing brand or design system. Use this **before** hi-fi work in a greenfield context: mocking hi-fi from scratch without committing to an aesthetic is the fastest path to AI-template output. Pick a direction first, then design within it.

The shared catalogue of slop patterns — template tells, density traps, numbering overuse, type and color defaults — lives in [SLOP-EXAMPLES.md](../../../SLOP-EXAMPLES.md). Check the direction against it before going hi-fi. The practical first-pass defaults for hierarchy, layout, typography, color, forms, surfaces, navigation, tables, content, and responsiveness live in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); bake them into the direction now so they are applied while designing, not cleaned up later.

## Phase 1: Confirm there's truly no existing context

Double-check: no brand guide, no existing app or product to match, no reference site the user wants to mimic, no partial design system in the codebase. If any exist, **stop and use them** — aesthetic direction is for true greenfield. If the user has a brand and forgot to attach it, ask for it before proceeding.

## Phase 2: Discover the intent

Ask the user (or confirm if stated): **three adjectives** for the desired feel; **audience**; **industry context**; **reference designs they admire** (and what specifically — the type, spacing, color, tone, density?); **off-limits** aesthetics or tropes.

If the user is unsure, propose 2–3 aesthetic directions framed by adjective and let them pick.

Name the real-world artifact this should belong to (shortlist binder, clinical monograph, board memo, field guide, terminal, etc.) and one visual mechanism it implies. Reject the "tasteful editorial" reflex — cream + display serif + sage/terracotta/copper + uppercase eyebrows + monogram tiles — unless the brief or brand explicitly calls for it.

## Phase 3: Commit to the system — make it concrete

Vague aesthetic statements ("modern and clean") produce generic designs. Commit on each axis:

### Typography

Pick **specific** fonts — headline, body (often the same family), and mono if needed — with weights and a type scale. 1–2 families maximum. For a UI sans, look for paragraph suitability (not too heavy, narrow, or wide), a large x-height, and a personality that matches the brand.

Avoid the overused defaults — Inter, Roboto, Arial, Fraunces, bare system stacks. Do not default to display serif + neutral sans as a shortcut to sophistication; if you choose a serif, say why the subject needs an editorial or historical voice. Otherwise commit to a strong grotesk or a grotesk + mono data pairing. Pick with intent: a humanist sans (Söhne, Suisse), a modern serif (Tiempos, GT Sectra), an editorial classic (Tiempos Headline, Canela), a typewriter mono (JetBrains Mono, IBM Plex Mono), a geometric sans (Söhne Buch, Visby), depending on the mood. If a paid foundry may be out of reach, name the closest free alternative (e.g., Söhne for production, Albert Sans / Geist free).

Define the type scale with a readable floor: body 16px, dense tables and secondary copy 15px, labels/navigation/metadata 14px minimum, nothing smaller. Plan the layout around that scale so larger type is absorbed by wider columns, wrapping, or stacking instead of shrinking. Commit to sentence case for headings and labels; do not use uppercase eyebrows or all-caps headings unless the brand explicitly does. Pair families with intent — anchor to the brand/logo if one exists, and plan to retune sizes and weights after any font swap because fonts aren't transferable. Plan a heading ladder: a large page title can use normal weight when size does the work, one line of a multi-line headline leads, section labels stay lighter than item titles, and descriptions are quieter than titles; don't let two large bold titles compete. A deliberate system-font stack is acceptable for an internal or performance-sensitive app when documented (no download cost), not as a silent default for public/branded work. Set a comfortable reading measure (roughly 70–80 characters) and constrain form/application widths to around 960–1024px.

### Color

Pick a tone — warm (cream, gold, terracotta), cool (gray, slate, ice, blue), or neutral (concrete, charcoal, off-white).

Then pick: a primary brand color (with light/dark variants), at most one accent, semantic colors (success/warning/error/info), and a 5–10 step neutral scale on the chosen tone. Use `oklch()` for harmony when building from scratch (`--brand-primary: oklch(55% 0.18 250)`). Subtly tone whites and blacks — pure `#FFFFFF`/`#000000` is harsh; match the tone (e.g., `#FAFAFA` / `#1A1A1A`).

Build neutrals as a fixed palette with roles (primary text, secondary text, icons, borders) rather than opacity-derived grays, which shift depending on the surface. Tie the neutral tone to the brand hue: cool brands can carry subtly blue-saturated grays; warm brands usually need truer neutrals. If tinting a gray scale, increase saturation slightly as it darkens so the temperature stays coherent. Verify every brand/semantic color in its actual text/UI role; for hard hues (orange, yellow, green), plan a light tinted surface with saturated dark text/icons rather than white text on a saturated fill. If the brand primary itself resembles a warning/disruptive hue (yellow or red), use a dark neutral from the brand palette for primary actions. Reuse existing palette colors for section backgrounds, inverted text, or an accent rule to add life without inventing new colors. Reserve accent color for the selected tab instead of coloring every tab.

### Density

Pick a spacing scale (4px or 8px base) and a density — tight (compact dashboards, dense data UIs), normal (typical product UI), or loose (editorial, marketing, premium, generous whitespace). Density is felt as much as seen. Match it to the artifact: working documents (shortlists, dossiers, memos, briefs) run compact with tight gutters, close rows, and measured display sizes — not modern-SaaS air or hero-scale headings. State explicitly which slop defaults you are avoiding. Spacing should scale with type size: if base type rises, margins, padding, line height, and control heights (commonly 40–48px) rise together. Use surface shifts, spacing, and light rules before adding borders; prefer one separation mechanism over border + shadow + background stacking.

### Layout, content, and responsiveness

Apply the guideline defaults while choosing the system, not after building. One primary action per screen; a proportional grid; sections and metadata grouped with their content; labels, spacing, and light rules before nested borders (UX-GUIDELINES.md §1, §3). Forms put labels outside inputs, use input length as an affordance, pair label and help copy with their field, and keep submit placement consistent app-wide (§4). Navigation keeps the global bar on top, puts the page title and its child links below, separates frequent from infrequent links, and shows item counts when sections hide content (§8). For data-heavy artifacts, specify aligned table cells, a label column instead of repeated cell labels, and distinct section-title rows (§9). Choose the mobile pattern deliberately — accordion, stacked columns, or horizontal scroll with a visible cue — and re-prioritize hierarchy on mobile instead of merely stacking (§11). Lead with context before asking for action, use direct action labels, and drop descriptions that repeat titles (§13).

### Border radius and shadow

Sharp (0–2px — utilitarian, brutalist, editorial), soft (4–8px — typical modern product), or pill/fully-rounded (playful, friendly, consumer). Shadows likewise: sharp / soft / none. One elevation system, not a mix. For soft natural depth, layer two shadows: a wider, softer/saturated blur plus a shorter, darker contact shadow. Replace border-only cards with subtle shadow when you want the surface to lift; flip card/page values so primary content is white on a lightly toned page rather than gray on white.

### Component style

Filled, ghost, outlined, or elevated. Pick a default, with secondary styles for hierarchy. Semantics are secondary to hierarchy: destructive actions stay quiet unless destructive is the primary action on the screen; active navigation and selected tabs use color/background/border rather than weight changes that shift layout.

### Imagery and iconography

Real photography (Unsplash, brand, stock), professional illustration, icons from an established set (Feather, Material, Phosphor, Heroicons), or honest placeholders when assets aren't available. Avoid hand-drawn SVG illustrations. Desaturate imagery that clashes with the palette; crop avatars consistently in circles; for busy background photos, desaturate and overlay the brand color with multiply blending so foreground content keeps contrast — or remove the photo from dense working surfaces. Keep UI icons lighter and smaller than adjacent text; contain small icons in a circle rather than blowing them up.

### Motion

Quiet (transitions on state changes only, 200ms ease), expressive (entrance animations, scroll-driven reveals), or playful (springs, micro-interactions on hover). Commit to one mode — mixed motion feels unintentional.

## Phase 4: Document the direction

Write the direction into the file — a comment block at the top of the source AND a visible "design system summary" in the rendered output, like a junior designer showing their thinking:

```
/* Aesthetic direction:
 * Editorial / serious / spacious.
 * - Type: Tiempos Headline (display) + Söhne (body). Free alt: GT Sectra → Albert Sans.
 * - Color: cool-neutral. #FAFAFA bg / #1A1A1A text. Brand: oklch(55% 0.18 250) deep blue. No accent.
 * - Density: loose. 8px scale, generous padding.
 * - Radius: 4px. No shadow — borders only.
 * - Components: ghost buttons; filled for primary CTA only.
 * - Imagery: real photography, full-bleed.
 * - Motion: quiet. 200ms ease, no entrance animations.
 */
```

## Phase 5: Apply, test, and keep consistent

Build a small surface (a hero, a card, a button group) with the direction and show it to the user early. Ask: "Does this read as [the three adjectives]?" If not — or the user pushes back on an axis — revise before going broader. A direction that fails at small scale gets worse as it scales up, not better.

Every subsequent design references the direction's tokens, not new inline values. If a new design needs an undefined value, **add it to the direction first**, then use it. When the direction matures, extract it into a tokens file (`design-system-extract`).

Summarize: the three adjectives, the committed choices per axis, any axes the user should review before you go broader, and the first surface built with the direction.
