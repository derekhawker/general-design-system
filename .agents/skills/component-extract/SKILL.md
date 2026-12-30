---
name: component-extract
description: Walk a design and identify reusable components, variants, and states, then emit a component inventory. Use when the user wants to turn a page or flow into a component library or design system.
---

# Component Extract: Identify Reusable Components from a Design

Walk a design and identify the reusable components hidden inside it; emit a component inventory the user can turn into a component library or design system. Use this when the user has a finished page or flow and wants to "make it a system," "build a component library," or hand off structured pieces.

**Pages are arrangements of components.** Extracting them turns a pile of one-offs into something maintainable. The shared first-pass standard for component behavior lives in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); use its sections on hierarchy, forms, surfaces, navigation, tables, states, and content as the standard the inventory must encode — input groups, status vs button semantics, progressive disclosure, destructive actions, and responsive patterns.

## Phase 1: Identify the surface

Determine what to walk — a single design file, a multi-page flow, or a whole project. Read all relevant files and build a mental model of the visual vocabulary in use.

## Phase 2: Walk the design and inventory

Section by section, for each visual element ask:

1. **Does this exact pattern appear more than once?**
2. **Could it reasonably appear elsewhere?** (A card style, form input, or header likely repeats even if it's in one place now.)
3. **Does it have variants?** (Button: primary/secondary/ghost. Card: with/without image.)
4. **Does it have states?** (Hover, active, disabled, focus, loading.)

Yes to any → component candidate. Group findings into the standard categories:

- **Foundational** — color, spacing, type, radius, shadow, and motion tokens (see `design-system-extract` for token-level detail)
- **Atoms** — button (primary/secondary/ghost, destructive treatment), input, input group, checkbox/radio/toggle, select, tag/chip/badge, avatar, icon (sizes + set in use), link
- **Molecules** — form field (outside label + input + adjacent helper + error), card, toast/alert (soft tint + dark text for contrast), modal, dropdown menu, tooltip, pagination, progressive-disclosure create action
- **Organisms** — header/nav (parent/child hierarchy, active state without layout shift), footer, sidebar, tab group, table (label column, section-title rows), form, hero, feature grid, empty state
- **Templates** — landing, detail, list/index, empty-state page

## Phase 3: For each component, document

- **Name** — short, conventional (e.g., `Button`, `FormField`)
- **Purpose** — one sentence on when to use it
- **Variants** and **sizes**
- **States** — default, hover, active, focus, disabled, loading (whichever apply)
- **Tokens used** — which color, spacing, type tokens it references
- **Composition** — what other components it's built from (e.g., `Card` uses `Button`)
- **Accessibility notes** — keyboard support, ARIA, contrast, label/input pairing, focus visibility, target size
- **Do / Don't** — at least one of each (e.g., "Don't stack two primary buttons in a row"; "Don't use a removable pill-with-X for a single non-removable status"; "Don't style a title like a button")

Also capture component conventions that are easy to break:
- form submit placement (consistent across the app, even if the side chosen is a judgment call)
- control heights (roughly 40–48px), border widths, radii, and icon weight
- label placement (outside inputs; placeholder as example), helper text adjacent to its action
- destructive actions: quiet secondary treatment unless destructive is the page's primary action
- progressive disclosure for secondary creation flows, expanding inline instead of hiding behind a redundant modal
- icon treatment: lighter/smaller than adjacent text; contain small icons in a circle rather than scaling them up
- heading/title hierarchy: one title leads per region; section labels stay lighter than item titles; descriptions stay quieter than titles; dense-data titles stay measured
- navigation: active/selected state uses color/background/border without layout shift; only the selected tab carries accent color; item counts appear when sections hide expandable content; frequent and infrequent links are separated

## Phase 4: Identify the gaps

Flag these as part of the deliverable — they're the work needed to turn the design into a real system:

- **Inconsistencies** — three slightly-different button styles where one should serve; mixed link treatments, date formats, radii, border widths, icon weights, control heights, or submit-button positions; recommend a canonical version
- **Mixed semantics** — titles styled as buttons, links that don't look clickable, single status flags styled as removable tags, or a delete-shaped X used for an archive action
- **Missing states** — hover without focus, no disabled state, active navigation that shifts layout, or a title link with no external-link cue
- **Missing variants** — e.g., delete actions in the design but no destructive button, or no quiet secondary destructive treatment
- **Missing form structure** — placeholder-only labels, stretched inputs, long unsectioned forms, or rarely used create forms that aren't behind progressive disclosure
- **Off-scale values** — spacing or sizes outside the established token scale; snap them
- **Guideline defaults missing** — components that lack the first-pass standards in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md): outside labels, sized inputs, attached table extensions, quiet secondary destructive treatment, active states without layout shift, responsive table behavior, or consolidated help and status chrome

## Phase 5: Emit and hand off

Write the inventory to a file (e.g., `component-inventory.md`), one section per component, structured as above — a doc the user can hand to a developer. Optionally render a "component library" page showing each component with its variants and states in a simple responsive grid.

Then suggest next steps: `design-system-extract` for tokens if not already done, building the library as real code, `polish-pass` on the components, or `make-tweakable` on the library. Summarize: components inventoried by category, inconsistencies and gaps flagged, output file path, recommended next step.
