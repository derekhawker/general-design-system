---
name: accessibility-audit
description: Review a design for WCAG accessibility issues—contrast, semantic HTML, keyboard navigation, motion, forms, and hit targets—and fix them. Use for accessibility audits, pre-ship reviews, or when a user asks to check accessibility.
---

# Accessibility Audit: WCAG and Inclusive Design Review

Review the current design for accessibility issues across contrast, semantic structure, keyboard navigation, motion, and forms. Fix any issues found. **Good accessibility is good design — it benefits everyone.** The shared first-pass standards for forms, contrast, hierarchy, and responsive behavior live in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); verify the design against them here, as the audit safeguards the same standard the build skills apply.

## Phase 1: Identify the surface to audit

Audit the HTML file the user just edited or asked about; otherwise the most recently modified design file; if unclear, ask. Read it end-to-end and note the framework in use, the expected level (WCAG AA by default), and any user-stated constraints.

## Phase 2: Run four review passes

Run the four reviews **sequentially** against the file, collecting findings as you go. Do not stop after the first issue — complete all four passes before fixing.

### Pass 1: Contrast and Color

1. **Text contrast.** Normal text (under 18px) needs 4.5:1; large text (18px+ bold or 24px+) needs 3:1; UI components (buttons, icons, focus rings) need 3:1. Compute the actual ratio for any color pair you can resolve; flag every failing pair with the ratio and the required minimum.
2. **Color-only signaling.** Flag any state communicated by color alone — green/red without an icon, links with no underline, charts with no legend or labels.
3. **Difficult combinations.** Red+green (most common colorblindness), blue+yellow at similar lightness, light gray on white, colored text on colored backgrounds with similar brightness.
4. **Whites and blacks.** Flag pure `#FFFFFF` on `#000000`; subtly toned (`#FAFAFA` / `#1A1A1A`) is preferred. Style recommendation, not WCAG.
5. **Sampled brand colors in context.** Never assume a brand/sampled color passes with white text or as a status color. Check the actual foreground/background pair and darken or shift hue until it passes. For hard hues (orange, yellow, green), prefer a light tinted background with saturated dark text/icons over darkening into brown or leaving white-on-color failing.
6. **Alert and dark-surface contrast.** Dark alert bars with white text easily fail; prefer soft semantic tint + dark text, and keep neutral alerts neutral. Inputs on dark brand bars should be slightly toned rather than blinding white, with an obvious focus state.

### Pass 2: Semantic HTML and Structure

1. **Heading hierarchy.** Exactly one `<h1>`, no skipped levels; headings describe content, not visual size.
2. **Right element for the role.** `<button>` not `<div onclick>`; `<a href>` not a styled `<div>`; `<label for>` linked to inputs; `<nav>`/`<main>`/`<article>`/`<section>`/`<aside>` landmarks.
3. **Alt text on every meaningful image.** Decorative images get `alt=""`; meaningful images describe what they convey (`alt="Wireless headphones, side view"` not `alt="product"`).
4. **Form labels.** Every input has an associated `<label>` (or `aria-label`). Placeholder text alone is not a label: put labels outside the input and use placeholders for examples. When a gray input fill replaces a border, darken placeholder text so examples stay legible against the fill. On long forms, divide fields into labeled sections and keep each label visibly closer to its own field than to the next field.
5. **ARIA only when semantic HTML can't.** Flag `role="button"` on a `<div>` that could be a `<button>`.
6. **Input affordance and measure.** Constrain forms to a readable width, size fields to the expected answer, and keep reading lines roughly 70–80 characters. Don't let inputs stretch across ultra-wide monitors or shrink text to fit a narrow column.

### Pass 3: Keyboard Navigation and Focus

1. **Keyboard reachable.** Everything clickable is Tab-reachable — hover-only menus, mouse-only dropdowns, and keyboard-inaccessible modals fail.
2. **Logical tab order.** Follows reading order; flag `tabindex` values greater than 0.
3. **Interaction patterns.** Modals close on Escape; dropdowns open with Enter/Space and arrow-navigate; forms submit on Enter from a field.
4. **Visible focus rings.** Flag `outline: none` without a visible replacement meeting 3:1 contrast against the adjacent background. Prefer `:focus-visible` over `:focus`.
5. **Skip links.** Recommend "Skip to main content" on pages with significant repeated navigation.
6. **State changes without layout shifts.** Active/selected navigation should not switch to a bolder weight if that nudges neighboring items; use color, background, or border instead while keeping the focus ring visible.

### Pass 4: Motion, Forms, and Misc

1. **`prefers-reduced-motion` respected.** Animations beyond a couple hundred milliseconds need a `@media (prefers-reduced-motion: reduce)` block that shortens or removes them.
2. **No flashing** more than 3 times per second (photosensitive epilepsy risk); flag and require pause controls.
3. **Form errors** are specific ("Email address is invalid" not "Invalid"), tied to their field visually and via `aria-describedby`.
4. **Required fields** marked with text and/or icon plus the `required` attribute, not color alone.
5. **Input types and autocomplete.** `type="email"`, `type="tel"`, `autocomplete` attributes for autofill and mobile keyboards.
6. **Hit targets** at least 44×44px on touch surfaces; form controls and buttons around 40–48px tall read comfortably.
7. **Minimum text size (legibility).** Flag any visible text whose computed font size is below 14px. 10–12px is always a failure; 13px is acceptable only for rare non-essential microcopy, never for navigation, labels, metadata, table cells, or essential copy. Body copy is 16px, dense tables and secondary copy 15px, and UI labels 14px minimum. If text does not fit, fix the layout — do not shrink the type.
8. **Scrolling and overflow.** Avoid scroll-jacking and nested scrollbars on utility pages. If a dense table must scroll horizontally on mobile, give it a visible overflow cue (fade or cut-off column) and keyboard access. Keep help text next to the action it supports.

## Phase 3: Aggregate and fix

Aggregate findings from all four passes into a single deduplicated list and fix each issue directly. For borderline cases (e.g., contrast at 4.4:1), apply the fix anyway — accessibility is the floor, not the ceiling. If a finding is a clear false positive or out-of-scope (e.g., a third-party embed you can't modify), note it and skip it.

Summarize: issues found by category (contrast / semantic / keyboard / motion-forms), issues fixed, and anything left for the user.
