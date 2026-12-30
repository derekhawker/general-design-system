---
name: polish-pass
description: Run the final quality gate before delivery: accessibility, AI-slop, copy, hierarchy/rhythm, and interaction-states reviews, aggregated and fixed. Use before shipping or whenever the user asks for a final polish.
---

# Polish Pass: End-of-Design Quality Gate

Run a comprehensive quality check before a design is shown to stakeholders or shipped. **A polished and an unpolished design are the same idea executed at different levels of care — and the gap is what people actually see.** This is the umbrella for the five narrower review skills; use it as the final gate before delivery.

The shared catalogue of slop patterns lives in [SLOP-EXAMPLES.md](../../../SLOP-EXAMPLES.md); use it when running the AI slop and hierarchy/rhythm passes below.

## Phase 1: Confirm scope

Polish the HTML file the user just finished or asked about; otherwise the project's main deliverable; if unclear, ask. Read it and note the medium (slide / page / mobile / dashboard), the deployment context (internal / customer-facing / marketing), and any stated constraints.

If the design is clearly mid-flight (broken layout, missing sections, placeholder content still being iterated), say so and ask whether to polish now or after the structure settles.

## Phase 2: Run five review passes

Run the five reviews **sequentially** against the file, collecting findings as you go. Each pass is the equivalent of one standalone review skill, scoped to this file. Do not stop after the first issue — complete all five passes before fixing, so the fix phase has the full picture.

1. **Accessibility audit** (`accessibility-audit`): contrast and color (WCAG AA minimums, color-only signaling, pure white/black); semantic HTML and structure (headings, button vs div, labels, alt text, ARIA discipline); keyboard navigation and focus (reachability, tab order, visible focus); motion, forms, hit-target size, and minimum text size (14px floor).
2. **AI slop check** (`ai-slop-check`): gradients; emoji decoration; default left-border cards; hand-drawn SVG; overused default fonts (Inter, Roboto, Arial, Fraunces, bare system stacks); the tasteful-editorial cream/serif/monogram template; landing-page shells on non-landing artifacts; gimmick controls; meta-copy; uniform cardification and grids where a table fits; repeated nested labels; tiny type; uppercase headings and labels; over-numbered sections, lists, and candidates; over-padded modern spacing and giant headings in working documents; brand/font mismatch and surface-level reference copying; pure white/black; invented colors; off-scale spacing.
3. **Copy audit** (`copy-audit`): remove UI instructions, defensive notes, marketing filler, repeated labels, hedging, and any line that carries no fact or decision cue; prefer labels and data.
4. **Hierarchy and rhythm review** (`hierarchy-rhythm-review`): primary/secondary/tertiary differentiation via size, color, weight, position, density, and the 5-second test; genre fit; squint test; spacing and type scale discipline; compact density match; number discipline (no decorative prefixes); legibility floor (≥14px labels, 15px dense copy, 16px body); sentence-case discipline; brand/font fidelity; repetition, strategic variation, palette discipline, section structure, alignment.
5. **Interaction states pass** (`interaction-states-pass`): per-element default/hover/active/disabled/focus/loading; transition timing (0.15–0.3s state changes, longer entry/exit); `prefers-reduced-motion`; action feedback and state visibility.

## Phase 3: Aggregate, deduplicate, prioritize

Aggregate findings from all five passes into one list. Merge duplicates (e.g., "focus ring removed" from both accessibility and interaction-states). Group into:

1. **Blockers** — accessibility failures (contrast under WCAG, missing keyboard support, removed focus rings, missing labels). These break the design for real users; fix all.
2. **Quality issues** — AI slop tropes, broken hierarchy, missing interaction states. These cheapen the design; fix all.
3. **Polish recommendations** — subtler improvements (color tone shift, spacing-scale tightening). Apply when in scope; flag when out.

## Phase 4: Fix and re-verify

Fix every blocker and quality issue directly. For ambiguous fixes (e.g., the design uses Inter but no brand font is stated), pick a defensible default and note it so the user can override. Note and skip clear false positives (e.g., a third-party embed's contrast).

Then re-check the high-risk areas: did contrast fixes wash out a brand color? Do the new focus rings overlap neighboring content? Does the primary CTA now actually feel primary? Fix what looks off; flag what you're unsure about.

## Phase 5: Final summary

Report concisely — the user can ask for detail:

- **Verdict** — "Ready to ship" / "Ready after user reviews flagged decisions" / "Needs more iteration before polish makes sense"
- **Blockers fixed and polish applied** — counts by category
- **Open decisions** — judgment calls to sign off (font choice, color tone shift, emphasis level)
- **Out of scope** — noticed but untouched (copy edits, content additions, new features)
