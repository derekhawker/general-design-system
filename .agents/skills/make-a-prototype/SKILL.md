---
name: make-a-prototype
description: Build a working single-file interactive prototype with real state, navigation, validation, loading states, and feedback, optionally inside a device frame. Use when the user wants a clickable prototype, mockup, or demo.
---

# Make a Prototype: Interactive Clickable Prototype

Build a working interactive prototype — clickable, navigable, with real state and feedback. Use this when the user asks for a prototype, mockup, demo, or "make it interactive." **Prototypes interact** — static screenshots strung together with `<a>` tags don't count; the point is to test the flow with real clicking, typing, validating, succeeding, failing. Apply [UX-GUIDELINES.md](../../../UX-GUIDELINES.md) as the build-time standard for hierarchy, typography, color, forms, surfaces, navigation, tables, copy, and responsive behavior — don't save it for review.

## Phase 1: Discovery

Confirm before building: **the flow** (screens, entry point, goal state — map it as a list); **the artifact genre** (tool, document, dashboard, shortlist sheet, game — not every flow is a landing page); **fidelity** (hi-fi or mid-fi); **device frame** (desktop browser, iOS, Android, macOS window); **variations** (one flow or several to compare); **brand / design system** (always confirm — if none, invoke `frontend-aesthetic-direction` first); **sample data** (real-looking content, no Lorem ipsum).

## Phase 2: Map screens and state

Write the flow down before building, and drop it into the file as a comment block so the user can see the plan:

```
Screens:
  1. Welcome — "Get started" CTA → 2
  2. Email entry — validate format → 3 on valid, inline error on invalid
  3. Profile — name, photo upload → 4
  4. Success — "You're in" → 1 (loop demo)

State:
  - currentScreen: 1
  - email: ""
  - emailError: null
```

## Phase 3: Build screen-by-screen

For each screen: mount it in the DOM (display toggling or React state within a single page); hi-fi visuals matching the design system — real components, not generic boxes; plausible real content (actual names, numbers); one primary CTA per screen, secondary actions smaller and de-emphasized; destructive actions quiet unless destructive is the primary job. Keep every visible font size at 14px or larger (16px body, 15px dense copy, 14px labels/metadata) and use sentence case for headings and labels. Keep a clear heading ladder: one title leads per region, section labels lighter than item titles, descriptions quieter than titles, and the page title below the global bar with its child links. Reserve accent color for the selected tab, and if the brand primary is warning-like (yellow/red), use a dark neutral from the brand palette for primary actions. Open on the working surface, not a hero. Remove any sentence that explains the interface or sells the concept; keep labels and data.

**Forms and controls.** Put labels outside inputs (placeholders are examples); when a gray input fill replaces a border, darken placeholder text so it stays legible. Divide long forms into labeled sections; group each label closer to its own field than the next field; size fields as affordances and constrain forms/reading measure (roughly 70–80 characters, ~960–1024px containers). Give controls comfortable heights (roughly 40–48px) and consistent submit placement. Put help text next to the action it supports. Collapse rarely used create flows behind a button that expands inline, and use a shared status strip instead of repeating status indicators. Prefer soft-tinted alerts with dark text, show active navigation with color/background/border without layout shift, keep transient processing notices neutral and clear them when done, and make links look like links and status values look like status (not buttons or removable tags).

**Navigation and flow.** Keep navigation on checkout/flow screens so users can recover; show a complete plan or order summary beside long forms; make parent/child navigation obvious (global bar on top, page title below owning child links); show counts when navigation hides content and move shared help out of repeated rows. Keep only the selected tab colored and leave the rest neutral (§8).

**Data and responsive.** For tables and dense data use real aligned cells and row borders, a label column instead of repeated cell labels, styled section-title rows, consistent date formats, and an attached "show more" extension rather than a floating link (§9). On mobile, re-prioritize hierarchy instead of merely stacking; pick the mobile pattern for long tables deliberately — accordion, stacked columns, or horizontal scroll with a visible cue — and prototype uncertain choices (§11).

Build the right device frame in HTML/CSS: an iOS frame, Android frame, macOS window, or browser window. The frame stays fixed; the prototype lives inside it.

## Phase 4: Wire up interactions

Every interaction wired, not just the happy path:

- **Navigation.** Primary CTAs advance, back moves backward, state persists across screens.
- **Form validation.** Empty submit → inline error; bad format → specific field-tied error; valid → proceed.
- **Loading states.** Async actions show a loading indicator and disable the button against double-submit. Fake the latency with `setTimeout` — don't skip the loading state because the work is fake; it's part of what's being tested.
- **Success and error feedback.** Toast, inline confirmation, or page transition; errors clear and tied to their field or action. Prefer soft-tinted alert surfaces with dark text rather than dark bars that fail contrast.
- **State changes.** Toggling, selecting, filtering all update the UI immediately. Active navigation updates without shifting layout (color/background/border rather than weight change), and selection state stays visible.

## Phase 5: Sub-state and persistence

Make meaningful sub-state reactive: selection state, filter/sort state, modal/dropdown open-state (focus moves into the modal, Escape closes it), form values and errors.

Persist what matters across reload via `localStorage`: current screen, form drafts, tweak values (see `make-tweakable`). Refreshing mid-iteration is one of the most common user actions — state that doesn't survive makes the prototype feel broken.

## Phase 6: Verify

Walk the full flow in a browser: every CTA leads somewhere, every form validates, every error is clear and recoverable, every async action shows feedback, every state change is visible, keyboard navigation works (Tab through, Enter to submit, Escape to close), focus is visible. If you can't verify a behavior, say so in the summary rather than claiming success.

## Phase 7: Variations (if requested)

Expose variations as tweaks in a floating panel (`make-tweakable`), side-by-side on a single HTML canvas, or in-prototype toggles. **Don't scatter v1.html / v2.html / v3.html across the project — one file, many variants.** Every variation still follows [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); exploring options is not license to break the 14px floor, sentence case, contrast, or component semantics.

Summarize briefly: what flows work, what's faked (e.g., "submit calls a setTimeout fake"), what's open for the user to decide.
