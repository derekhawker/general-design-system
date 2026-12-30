---
name: make-tweakable
description: Add a floating Tweaks panel to a finished HTML design so the user can adjust colors, fonts, spacing, copy, layout variants, or feature flags live, with persistence. Use when the user wants to play with options or make a design adjustable.
---

# Make Tweakable: Add In-Design Tweak Controls

Add a floating control panel to a finished design that lets the user adjust selected aspects live — colors, fonts, spacing, copy, layout variants, feature flags. Use this when the user wants to "play with options," "see different versions," or compare visual choices. **One file, many variants** — no v1.html / v2.html / v3.html scatter.

## Phase 1: Identify what should be tweakable

Confirm with the user — or propose and check — which aspects to expose: color (primary, accent, background tone), typography (family, base size, scale ratio), density (tight / normal / loose), layout variant, component variants (filled/ghost buttons, card treatment), copy (headline, subhead, CTA text), feature flags (show/hide sections).

**Keep the tweak surface small** — 3–8 controls. A few meaningful axes to explore, not a Figma clone. If the user didn't ask for tweaks but the design has obvious axes of variation, add 1–2 by default to surface interesting possibilities.

Every preset must still meet the shared first-pass standard in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md): keep the 14px floor, sentence case, verified contrast-safe color roles, fixed neutrals, consistent control heights, and clear hierarchy semantics. Don't expose a tweak whose default introduces tiny type, uppercase labels, border soup, a competing primary action, or a warning-hue primary action.

## Phase 2: Design the tweak panel

The panel lives inside the prototype, floating (typically bottom-right), semi-transparent with a subtle border, titled **"Tweaks"**. Use the right control per value type: color picker for colors; dropdown or button group for fonts and variants; slider with sensible min/max for numbers; toggle for booleans; text input for copy. Keep controls compact — a narrow stacked column beats a sprawling panel. Panel controls get the same labels, focus rings, states, and 44×44px touch targets as the rest of the artifact.

## Phase 3: Wire up the live updates

Use CSS custom properties for visual tokens so everything referencing them updates:

```js
document.documentElement.style.setProperty('--tweak-primary', newColor);
```

For non-CSS values (copy, layout variants, feature flags), use JS state with re-render or DOM manipulation.

## Phase 4: Add toggle, persistence, and optional host protocol

Provide a small, unobtrusive toggle control (or keyboard shortcut) that shows and hides the panel. Persist changed values to `localStorage` under a stable key so they survive reload.

**Optional host protocol.** If the file runs inside a host that supports the edit-mode toolbar protocol, register the listener **before** announcing availability — otherwise the activate message lands on nothing:

1. Register a `message` listener on `window`:
   - `{type: '__activate_edit_mode'}` → show the Tweaks panel
   - `{type: '__deactivate_edit_mode'}` → hide it
2. Then announce availability with `window.parent.postMessage({type: '__edit_mode_available'}, '*')`.
3. On change, post partial updates: `window.parent.postMessage({type: '__edit_mode_set_keys', edits: {primaryColor: '#FF6600'}}, '*')`.

Only add the host protocol when a host is actually expected; standalone files should not emit host messages.

## Phase 5: Persist defaults on disk

Wrap tweakable defaults in comment markers so a host can rewrite them:

```js
const TWEAK_DEFAULTS = /*EDITMODE-BEGIN*/{
  "primaryColor": "#D97757",
  "fontSize": 16,
  "dark": false
}/*EDITMODE-END*/;
```

The block between markers **must be valid JSON** (double-quoted keys and strings), and there must be exactly one such block, inside an inline `<script>` in the root HTML file. Standalone files load defaults from this block, then overlay any saved `localStorage` overrides.

## Phase 6: Hide the controls when off

With Tweaks toggled off, the panel is entirely hidden — not dimmed, not collapsed to a corner. Provide a small, unobtrusive toggle button or keyboard shortcut so the panel can be reopened, but keep the panel itself fully hidden so the design reads as a finished artifact. When capturing or presenting the finished design, hide the toggle as well.

## Phase 7: Verify and summarize

In a browser: toggle the panel on/off; change each tweak and confirm it updates live; reload and confirm values persist; confirm every preset still meets [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); check the design reads as a finished artifact with the panel off.

Summarize: tweaks exposed and their value types, defaults, tweaks considered but excluded (and why), whether the set covers the user's exploration axes.
