---
name: make-a-deck
description: Build a single-file HTML slide presentation with fixed-size 16:9 slides that letterbox to any viewport, keyboard navigation, and optional speaker notes. Use for decks, presentations, slides, or pitches.
---

# Make a Deck: Slide Presentation in HTML

Build a slide presentation as a single HTML file with fixed-size slides (typically 1920×1080, 16:9) that letterbox to any viewport. Use this when the user asks for a deck, presentation, slides, or pitch. Build the scaling shell as part of the file so the deck works standalone.

## Phase 1: Discovery

Confirm before building: **audience** (determines tone and density); **format** (aspect ratio — 16:9 default — and slide count: a 10-minute deck is ~10 slides, a 30-minute one ~20–25); **tone** (formal corporate, casual internal, marketing-bold, technical); **source content** (read any PRD or existing material before sketching); **speaker notes** (off by default, only when explicitly requested); **brand / design system** (always confirm — if none, invoke `frontend-aesthetic-direction` before drawing).

If the user gave enough context (e.g., "make a 5-slide deck for engineering all-hands from this PRD"), skip the question round.

## Phase 2: Plan the layout system

Before building any slide, commit to a layout system and vocalize it in a comment block at the top of the file. Apply [UX-GUIDELINES.md](../../../UX-GUIDELINES.md) to the plan on the first pass: one primary message per slide, a deliberate heading ladder with one line of a multi-line headline leading, consistent container width, verified color roles, one separation mechanism per surface, and plain direct copy (§1–§3, §5–§7, §13). A typical deck has 4–6 layout types: cover/title, section header (full-bleed color or image), content slide (headline + chart/image/list), quote/pull-out, comparison/two-column, closing/CTA. For each: background treatment, headline size and position, body content area, footer (page number, brand mark, none).

Limit the deck to **1–2 background colors**; section headers may break to a third, no more.

## Phase 3: Build the deck shell

Build a self-contained deck shell (no external starter is bundled with this repository). It must handle: proportional scaling/letterboxing of a fixed-size stage to any viewport; keyboard and tap navigation (arrows, space, swipe); a visible slide counter; `localStorage` persistence of the current slide; and print-to-PDF styles. Each slide is a direct child `<section>` of the stage element.

Give each slide a `data-screen-label` so the user can reference it by name when commenting (`<section data-screen-label="01 Title">`). **Labels are 1-indexed** to match the slide counter the user sees.

## Phase 4: Build slide-by-slide

Build in order, and show the user the file after 1–2 slides — don't perfect 15 in private and then reveal. Per slide:

- **Type.** Body never under 24px on a 1920×1080 canvas, ideally 32px+; headlines 60–96px+. Use sentence case for headings, labels, and buttons; plan the heading weight ladder so a supporting headline line is lighter and section labels stay quieter than the slide's point (§2, §6).
- **Hierarchy.** One primary message per slide; supporting elements smaller and more muted. One primary action where a slide asks for one; destructive actions stay quiet unless they are the slide's job (§1).
- **Imagery.** From the design system, or honest placeholders (striped background, monospace label). No hand-drawn SVG filler. Keep icons lighter and smaller than adjacent text; desaturate photos that fight the palette (§10).
- **No filler slides.** "Why choose us?" / "About this deck" cost the user attention — cut them. Lead with context before the ask; use direct action labels; drop descriptions that repeat the headline (§13).
- **Charts.** Show what matters; cut columns and data points that don't support the slide's point. For comparisons, use real aligned tables, put repeated labels in a row-header column, and keep date and number formats consistent (§9).
- **Color and surfaces.** Verify sampled brand colors in role; prefer soft-tinted alerts with dark text; separate surfaces with spacing, a rule, or one shadow instead of border + shadow + background stacking (§5, §7).

Use the design system's spacing and color tokens — no new values inline.

## Phase 5: Speaker notes (only if requested)

When asked: add a `<script type="application/json" id="speaker-notes">` array in the head, one entry per slide, written as full conversational scripts (not bullet outlines). Slides with notes can carry less on-screen text. Have the shell render or toggle the notes.

## Phase 6: Verify and deliver

Walk the deck top to bottom in a browser: scaling at multiple viewport sizes, counter increments correctly, keyboard nav (arrows, space) works, nothing overflows slide bounds, type meets the 24px+ minimum, contrast passes WCAG (invoke `accessibility-audit` for thoroughness), and the first-pass [UX-GUIDELINES.md](../../../UX-GUIDELINES.md) defaults hold for hierarchy, tables, copy, and responsive behavior.

For end-of-turn delivery, surface the final HTML file and run a verification pass yourself — render it headlessly (Playwright or a browser automation tool) and check scaling, layout, and overflow. Verify in-loop and report findings as a short list. Summarize briefly: caveats (e.g., placeholder imagery still needed), next steps (e.g., real charts to swap in), and decisions the user should sign off on.
