# UX guidelines

Practical UX guidelines distilled from transcripts of the six-video **Refactoring UI** YouTube series by Steve Schoger (2018–2019). Each guideline comes from a live page review; timestamps point to the video timeline, and the links below open the source.

Apply these while designing — when choosing hierarchy, layout, typography, color, forms, surfaces, navigation, tables, content, and responsive behavior — not just as a late review checklist. Use them with [SLOP-EXAMPLES.md](SLOP-EXAMPLES.md), the system prompt, and the production, system, and review skills from the first pass; the review skills verify the same standard. The series predates several rules this repository now holds, so the **Adaptation notes** at the end override era-specific examples (sentence case, 14px type floor, compact density, no silent system-font default). The transferable principle is the guideline; the 2018 pixel values are examples, not tokens.

| Key | Video | Length |
| --- | --- | --- |
| WP Pusher | [Refactoring UI: WP Pusher Checkout Page](https://www.youtube.com/watch?v=5gdYHlYAKDY) | 11:13 |
| Bad About | [Refactoring UI: Bad About](https://www.youtube.com/watch?v=S6-q5BheEYU) | 14:29 |
| Resolute | [Refactoring UI: Resolute](https://www.youtube.com/watch?v=BMHUKij1yUE) | 16:43 |
| WSS | [Refactoring UI: WSS](https://www.youtube.com/watch?v=ZJj7uNdzPpM) | 14:54 |
| Tuple | [Refactoring UI: Tuple](https://www.youtube.com/watch?v=RC9cYdbQ-_c) | 12:10 |
| Transistor | [Refactoring UI: Transistor](https://www.youtube.com/watch?v=ZT4WRRhacWk) | 17:41 |

## 1. Hierarchy and emphasis

- **One primary action per screen.** Demote competing actions to outlined/secondary treatment; don't let two filled buttons fight for the same job. A second warm-colored button can still compete even when it has a different hue. (Bad About 8:18, 10:43)
- **Semantics are secondary to hierarchy.** Destructive actions should not automatically be loud red. If destructive isn't the page's primary action, give it a quiet secondary/tertiary treatment — soft gray, heavier label, a small icon — and move it away from the title to prevent accidents. (Transistor 8:24)
- **Let the decision value dominate.** Separate the price value from currency and billing cycle; make the value large and bold, bold the values that differentiate plans, and italicize secondary renewal/reassurance copy. (WP Pusher 5:56)
- **De-emphasize repeating chrome so content leads.** Reduce the weight/contrast of a heavy header, a support note, or repeated per-row help icons when they compete with the data. (Bad About 2:29, 5:33, 4:20; WP Pusher 3:08)
- **Don't make titles look like buttons.** Remove button styling from labels/titles, then differentiate the section title from the linked title by weight so they stop competing. Add an external-link cue when a title actually navigates. (Transistor 7:23, 8:08)
- **Make clickable things look clickable and links look like links.** Use consistent link treatment across the app and a darker, accessible brand variant for links on white. Attach arrows to status items that are also links. (Resolute 7:20, 12:31; WSS 5:08; Transistor 16:05)
- **Show the active state without shifting layout.** Prefer color, background, or a border over switching to bold weight, which nudges navigation items when state changes. (Transistor 3:49; Bad About 9:55; Resolute 12:28)
- **Lead with context before asking for action.** Put the signup form after the explanation of what the product is, not before the reader knows why they should care. (Tuple 0:56)
- **Hide secondary creation flows behind progressive disclosure.** If posted notes are the point, collapse the create form behind a clear action and expand it inline on click. (Resolute 9:28)

## 2. Headings and titles

- **Let the page title's size carry the hierarchy; weight is optional.** When a title is already large, normal weight can be enough — an extra-bold page title takes focus away from the content. (Resolute 13:47)
- **Make one line of a headline lead.** If a multi-line headline feels underpowered, increase its size, remove bold from the supporting line, and use a heavier/black weight only when the face has it and the tone calls for energy. (Tuple 2:23, 2:34, 2:41, 3:00)
- **Balance section titles against the titles they introduce.** When an item title matters more than its section label, two large bold titles fight for attention; reduce the section title's weight so the content title leads. (Transistor 8:08)
- **De-emphasize heavy header chrome by lightening its title.** Matching the content surface, inverting text, adding breathing room, lightening the title, and moving help beside the title stops the header from stealing focus from the posts. (Bad About 5:33)
- **Let layout replace a title bar when it already creates emphasis.** A wide layout with whitespace can replace a heavy top title bar; keep panel separation with a thin top accent rule that can also carry brand color. (Resolute 2:07)
- **Put the page title under the global bar, not in a corner.** Logo/global nav belongs at the top; the page title sits below it and owns the page's child links. Remove duplicate links and use a "More" menu for overflow. (WSS 2:26, 5:48)
- **Write titles that state the point, then quiet the description.** If items are hard to scan, give each one a clear title and move the existing sentence into supporting detail; de-emphasize the description with lighter weight/color so titles pop. (Tuple 8:26, 8:49)
- **Reduce oversized titles in dense data.** Table and chart section titles should not outshout the rows people need to compare; shrink them so the data scans. (WSS 7:28, 7:35)
- **Keep a title with its body.** When a header background is removed, left-align the centered title with the body and let the text flow as one article; don't leave a detached title over a separate block. (Tuple 1:31, 2:03)
- **Use a display face on the page title when it earns the emphasis.** A bold display family can give the page title personality while the body stays calmer; anchor the pairing to the brand/logo. (Bad About 12:15, 13:21)
- **Number titles only when order is real.** WP Pusher adds numbers to bring order to titles; this repository rejects decorative numbering — see adaptation notes. (WP Pusher 7:40)

## 3. Layout, spacing, and alignment

- **Constrain reading and form width.** Long lines and stretched inputs are tiring. Target roughly 70–80 characters per line; use a max width around 960–1024px for application pages instead of allowing forms to span ultra-wide monitors. (WSS 13:21; Tuple 1:42; Resolute 1:00; Transistor 1:20)
- **When a text block is still too wide, increase type before shrinking the container alone.** A paragraph narrower than every other container looks accidental; bumping 16px to 18px shortens the measure while keeping alignment, then lighten color to control contrast. (Transistor 4:29)
- **Use a proportional grid.** A 12-column grid divides cleanly into halves, thirds, and quarters: quarter sidebar + three-quarter main; one-third label/explanation + two-thirds form; two-thirds title + one-third actions; 50/50 split where two elements share focus. (Bad About 9:10; Resolute 1:24; Transistor 10:15)
- **Combine related cards into one prioritized surface.** When adjacent cards split into two meanings (urgent countdown vs quick links), merge them into one surface with internal rows; make the important row taller and keep its icons while de-emphasizing quick links. (WSS 3:02, 3:42)
- **Section long forms and dense panels with labels, spacing, and light rules.** Divide into named groups, add liberal spacing and a light separator, then remove redundant borders that no longer carry weight. (WP Pusher 1:14, 1:57)
- **Group metadata and actions with their content.** Put author and date together with a dot separator, move action icons beside them, and use an inline text link for "show more" instead of a clunky button. (Bad About 1:33, 2:13)
- **Stack paired controls to save horizontal space.** Two vertical vote arrows use less width and feel more natural stacked; align the accompanying label baseline with the first line of the content title. (Bad About 2:55, 4:12)
- **Scale spacing with type.** Bumping base type from 14px to 16px means margins, padding, line height, and control heights should rise too; otherwise the larger type feels cramped. Also increase horizontal padding when vertical padding grows. (Transistor 2:00, 6:53; WP Pusher 7:58)
- **Tighten outside gaps when inside padding does the breathing.** If panels already have generous internal spacing, remove redundant gaps between panels to reduce page height. (Bad About 5:24)
- **Align to a shared scanline.** Indent body text past a leading icon so text lines up; align inputs and buttons across panels along the same x/y axes so the eye flows down the page; swap adjacent elements when that restores alignment. (Transistor 6:19, 5:27, 10:27)
- **Use full-width rules to anchor detached UI.** A right-aligned button or breadcrumb that floats under wrapped text feels unattached; a border spanning the container ties it to the surrounding structure without boxing it in. (Resolute 8:33, 13:20)
- **Avoid scroll-jacking and nested scrollbars on utility pages.** Fixed scroll points that mimic tab navigation plus an inner scrolling table cause jarring behavior; consolidate into one natural scroll area. (WSS 0:25)
- **Choose the mobile pattern deliberately.** For long tables/sections, compare accordions, horizontal scroll with a visible cue, stacked columns, and tabs; accordions often beat horizontal scroll for long sections, while horizontal scroll is a valid literal fallback with a fade/cut-off affordance. Prototype when unsure. (WSS 12:05)

## 4. Forms and inputs

- **Labels live outside inputs; placeholders are examples.** Placeholder-only labels vanish while typing and confuse long forms. Move labels above/outside, then use example placeholder text inside. (WP Pusher 0:39)
- **Divide long forms into named sections.** Group related fields under section labels with generous spacing and a light rule; drop extra borders once structure is clear. (WP Pusher 1:14)
- **Use input length as an affordance.** Size fields to the expected answer (short email field, short codes, constrained long forms); don't let every field stretch to the viewport. (WP Pusher 2:30; Resolute 1:00)
- **Pair a one-third label/help column with a two-thirds field column** for long forms. It shortens inputs, centers the working area, and gives a natural home for helpful notes. (Resolute 1:24)
- **Group each label with its own field.** The gap between a label and its field should be smaller than the gap before the next field; tune vertical margin so field groups read as pairs. (Resolute 2:59)
- **Style inputs for their surface, not with default borders.** Off-white/gray inputs on white remove border clutter and make the field feel clickable; darken placeholder text when the fill is gray so it stays legible. White inputs on a subtle gray surface (or a white-to-subtle-gray gradient) avoid muddy shadows; slightly saturate inputs on a dark brand bar so white isn't blinding and focus remains obvious. (WP Pusher 2:06, 2:23; Bad About 10:28; Resolute 14:37; Tuple 7:24)
- **Consolidate multi-part fields when the platform supports it.** One card-number input instead of four narrow fields shortens and simplifies checkout. (WP Pusher 2:43)
- **Give controls generous, consistent height.** Roughly 40–48px control heights read comfortably; when borders go to 2px to match the system, soften border color so the border doesn't look heavier. (Transistor 10:51, 11:11)
- **Keep help text near the action it supports.** Move upload help beside the upload button instead of leaving it detached. (Transistor 12:29)
- **Keep form submit placement consistent across the app.** Left vs right alignment matters less than always using the same position; the video notes accessibility concerns raised about right alignment and recommends confirming the choice before a global change. (Transistor 14:47)
- **Make input + submit one input group when they are one control.** Remove the separate container once it no longer overlaps content, and use a shadow to restore depth. (Tuple 6:40)
- **Collapse rarely used create forms behind a button** that expands inline, echoing the other create actions on the page. (Resolute 9:28)
- **Label embedded previews and samples.** If a settings screen embeds a preview or sample card, add a visible label so the reader knows what it is. (Transistor 12:40)

## 5. Color, contrast, and neutrals

- **Verify every sampled brand color; never assume it passes.** White text on a sampled blue sidebar and a green success state both failed contrast; darken the blue and darken/shift the green hue toward the brand until they pass. (WP Pusher 8:16, 8:47; Bad About 7:35; Resolute 7:20)
- **For hard-to-access hues, invert to a tinted light background with dark text.** White on orange fails; darkening orange turns it brown. Use a lighter, slightly yellower tint with saturated dark text (and a light-green background with dark-green check instead of white on green). (Bad About 7:52; Transistor 11:47, 14:01)
- **Use a dark neutral as the primary action when the brand hue reads as warning.** If the brand color is yellow or red (warning/disruptive), a dark neutral from the brand palette can carry primary actions while semantic hues stay reserved for actual warnings. (Transistor 11:53, 12:18)
- **Reserve color for the selected tab.** Rainbow-colored tabs make the selected tab unclear and pull focus from the data; color only the active tab, or give it a small accent rule at the top, and keep the rest neutral. (WSS 7:00, 7:25)
- **Build a fixed neutral palette instead of opacity-derived grays.** Reduced-opacity black over different backgrounds produces unpredictable grays. Define roles — primary text, secondary text, icons — or a 9–10 step neutral scale with documented light/dark contrast; don't mix loosely related grays. (Bad About 11:35; Transistor 2:17)
- **Tone neutrals to the brand.** Cool brands can tolerate/suit gray saturated with the brand blue; warm brands like orange pair better with truer neutrals. If tinting grays, increase saturation slightly as they darken so the page temperature shifts coherently. (WP Pusher 9:03; Bad About 11:59)
- **Derive secondary text deliberately.** Instead of opacity, pick a lighter color and shift hue slightly (around 10°) so it reads secondary yet stays vibrant. (Tuple 8:49)
- **Reuse a small palette to add life.** Use existing brand colors for alternating section backgrounds and inverted text instead of inventing new colors; a thick accent border adds brand energy without a giant colored header. (Tuple 3:14, 7:59; Resolute 2:21)
- **Ground a new palette in real in-context examples.** If picking colors blindly, limit the palette with a gallery of professional work and choose a color you can see working in context. (Tuple 3:46)
- **Prefer soft-tinted alerts with dark text.** Dark alert bars with white text are hard to keep accessible; a soft semantic tint with dark text is easier to read, and neutral information shouldn't borrow success/error colors. Strengthen severity with an icon, move accent rules to the top to match panels, and darken text/lighten the background plus line-height when an alert feels muddy. (Transistor 13:26; Resolute 7:35, 8:01)
- **Treat clashing or busy photos.** Desaturate images that fight the palette; for background photos, desaturate and overlay the brand color with multiply blending so foreground text keeps contrast — or remove the photo from dense content. (WP Pusher 7:24; WSS 1:19)

## 6. Typography

- **Anchor type choices to the brand.** The logo or existing site often points to a higher-quality family; pick 1–2 families and pair them with intent. Fonts are not transferable: retune sizes and weights whenever you swap families. (WP Pusher 10:09; Bad About 12:15; Resolute 15:01; WSS 9:40; Tuple 2:41)
- **Choose a UI sans for paragraphs and screen legibility.** Look for a family suitable for paragraphs (not too heavy, narrow, or wide), with a large x-height and somewhat geometric shapes, that also matches the brand's personality. (WSS 9:40, 10:09)
- **A deliberate system font stack is valid for a performance-sensitive internal app.** The video contrasts a heavy brand webfont on the marketing site with a system stack inside the app: no download cost and still polished. Document the choice rather than letting a bare stack happen by default. (Resolute 15:03; Tuple 2:41)
- **Emphasize with restraint.** When many phrases are bold, nothing stands out; remove the bold and italicize the words that actually carry spoken stress (read the copy aloud to find them). (Tuple 4:34)
- **Make repeated small labels scannable through hierarchy rather than shrinking type.** Use placement and weight deliberately; avoid tiny action text — see adaptation notes on uppercase labels. (Bad About 3:30; Resolute 5:48, 11:18)
- **Use print-style accents only for editorial long-form.** Drop caps and small caps can mark an article opening; if used, manage cap height, weight, and letter spacing. Keep them out of working documents. (Tuple 5:39, 6:08)

## 7. Surfaces, borders, and shadows

- **Replace border-only depth with a layered shadow.** A natural-looking shadow combines a wider, softer/saturated blur with a shorter, darker contact shadow; use it to let cards pop without outline clutter. (WP Pusher 9:35; Bad About 6:24)
- **Flip page vs surface values so primary content is white.** Gray cards on a white page recede; a gray page with white cards brings the main content forward. (Bad About 6:08)
- **Restore container boundaries when a background is removed.** Removing a background photo also removes a chart's edges; give the page/container an off-white surface and subtle shadow so busy data stays contained. (WSS 6:40)
- **Use background shift + spacing + one shadow instead of border soup.** Adjacent sections can separate with slightly different surfaces and more space; once a container has a shadow and darker/off-white section, remove its border. (Transistor 9:37)
- **Remove borders once hierarchy is doing the work.** Spacing, section labels, and light rules can replace redundant borders; keep a light rule only where it structures (form sections, table headers, anchored controls). (WP Pusher 1:57; Resolute 4:01; Transistor 9:56)
- **Don't make single status values look like removable tags.** Pills imply a group of clickable/removable tags; for one persistent flag per row use a checkbox/status treatment, not a pill with an X, especially when the action archives rather than deletes. Use a badge for a status that changes, and keep it distinct from button styling. (Resolute 4:07, 13:56)
- **Keep elevation consistent.** One shadow treatment for cards/panels; don't mix border-card and shadow-card recipes on the same surface level. (WP Pusher 9:35; Bad About 6:24; WSS 6:54)

## 8. Navigation, states, and flow

- **Keep navigation on checkout/flow pages.** A promotional link can land users mid-flow with no context; include the site nav bar so they can recover and navigate. (WP Pusher 3:51)
- **Show the complete plan/order summary beside the form.** A right-hand sidebar with plan details and a switch-plan action reassures the buyer and lets you remove the plan dropdown from the form, shortening it. (WP Pusher 5:02)
- **Don't hide a key selection behind a redundant overlay.** If selecting a plan opens an overlay showing the same view, put plan selection directly at the top of the view. (WSS 9:24)
- **Consolidate duplicated status across the page.** A single sticky status strip inside the viewport can replace repeated indicators and remove duplicate chat/nav chrome. (WSS 3:42)
- **Make parent/child navigation obvious.** Logo/global nav belongs at the top; the page title owns child links below it. Don't place child links on the same row as the global logo; remove duplicate links and use a "More" dropdown for long child navigation. (WSS 2:26, 5:48)
- **Move shared help out of repeated rows.** One help entry in the sidebar can replace the same help icon repeated on every post/row. (Bad About 4:20)
- **Keep secondary notes subordinate to the action.** De-emphasize a support note under the purchase button (remove bright background, use muted text, center it under the button, add a small accent icon) so it doesn't compete with checkout. (WP Pusher 3:08)
- **Show counts when navigation hides content.** If sections expand to reveal more posts or records, include the item count in the navigation so readers know what is tucked away. (Bad About 9:40)
- **Separate frequent from infrequent navigation links.** Add a dividing rule between groups, and give the active link a border/background plus brand-colored icon. (Resolute 12:28, 12:55)
- **Promote a primary utility action in the top bar when it anchors daily work.** If search is the most important daily tool, give it the brand surface, invert the logo, slightly saturate the input, and use a white focus state. (Resolute 14:14)
- **Let transient status messages match their moment.** A processing notice should appear when it is relevant and disappear once complete; keep it neutral unless it is truly success or error. (Transistor 12:48, 13:14)
- **Prefer inline expansion over a redundant modal** for lightweight creation/edit flows. (Resolute 9:28)

## 9. Tables, charts, and dense data

- **Use real table alignment for comparable values.** Give each item a cell and row borders so columns line up; independent columns break alignment as soon as one value wraps. (WSS 7:50)
- **Move repeated labels into their own column.** Repeating the same label beside every value in every column is a common pricing/compare mistake; add a row-header/label column and let cells hold only values. (WSS 8:20)
- **Style section-title rows as rows.** Use a muted background, omit horizontal rules inside those rows, and keep them shorter than data rows; use consistent date formats across tables. (WSS 8:47; Resolute 6:52)
- **Put secondary attribution in a lighter style and its own column.** Notes/change history belong in a dedicated column; the author can be lighter text within it. (Resolute 3:40)
- **Attach "show more" extensions to the table.** A floating blue link feels detached; add a bottom border, subtle gray background, and dark bold text so it reads as a clickable extension of the table. (Resolute 5:18)
- **Place create actions inline with short lists.** If a table/list never gets long, put the add action in line with it rather than in a corner; users scan existing items first. (Resolute 5:48)
- **Fit the table to the page's shared measure.** Reduce table max-width and type size so it lines up with the header/container above; in dense charts, shrink section titles before shrinking the data. (WSS 7:28, 9:16)
- **Cut irrelevant table help text and excess titles.** Remove help copy that no longer applies after layout changes; reduce oversized titles so the data is easy to scan. (WSS 7:28)

## 10. Icons and imagery

- **Keep icons lighter and smaller than adjacent text.** Solid icons can overpower body copy; lighten and reduce their size so they support rather than compete. (Bad About 1:46; Resolute 12:15)
- **Don't blow up small icons; contain one in a circle.** Detail-poor UI icons look clunky at large sizes; regular-size icon inside a circle feels bigger and unifies section icons. (Transistor 6:26; WSS 4:19)
- **Match icon style to the brand.** Neutral line icons may fight playful rounded illustrations; switch to a set whose outlines/rounding match the marketing site. (Resolute 11:27; WSS 4:42)
- **Use meaningful icons as list markers.** Replace default bullets with a check/arrow or an icon that represents the item; align note text with its icon, then place name/date below as secondary metadata. (WP Pusher 6:25; Tuple 9:25; Resolute 10:49)
- **Desaturate clashing imagery and crop avatars consistently.** Circular, desaturated profile photos blend into a palette more than mismatched rectangles. (WP Pusher 7:23)

## 11. Responsive behavior

- **Re-prioritize hierarchy on mobile instead of merely stacking.** Move secondary "About"/social links to the footer, collapse page navigation into an expand/collapse menu, and stack status labels under icons where that saves header height. (WSS 11:35)
- **Pick the right pattern for long mobile tables.** Dropdown vs accordion vs horizontal scroll vs stacked columns each has a cost; accordions suit long sections where scrolling back to top tabs is painful; horizontal scroll is a valid fallback when paired with a fade/cut-off cue; sometimes a zoomed-out desktop view is preferable. Prototype uncertain choices rather than guessing. (WSS 12:05)
- **Prioritize efficient movement over fitting everything in one view on mobile.** A dense desktop table cannot show all columns on a phone; decide whether scanning or moving around matters more for the task. (WSS 12:33)

## 12. Consistency and iteration process

- **Solve one complex panel first, then transfer the treatment.** Start with the hardest layout, prove the pattern, and copy the alignment/spacing/icon/control changes to sibling panels. (Transistor 5:30, 14:17)
- **Separate global template changes from page changes.** On shared templates, audit what a global change does to every page before committing; touch page-specific layout after. (Transistor 0:54, 14:55)
- **Normalize shared values across the product.** Match corner radius on buttons and panels, border widths, icon set/weight, link styles, date formats, control heights, and submit positions. (Bad About 6:00; Resolute 6:52; Transistor 11:11)
- **Carry coupled adjustments together.** Increasing font size requires spacing adjustments; increasing border width requires softening its color; changing font family requires retuning sizes/weights. (WSS 2:02, 10:55; Transistor 11:13)
- **Respect daily-use tools.** For internal tools users know well, prefer cosmetic/alignment/scroll fixes over structural rearrangement that breaks muscle memory. (Resolute 0:24)
- **Borrow from reference sites to learn, then define your own identity.** Copying a design is useful practice; deviate and pick your own palette/type/layout so the result fits your product. (Tuple 0:27)

## 13. Content and sequence

- **Sequence persuasion before commitment.** Show what the product does before asking for signup; once the pitch reads like an article, remove splitting background blocks and keep flow continuous. (Tuple 0:56, 1:31)
- **Attach form intro copy to the preceding paragraph.** When a form is no longer a standalone card, make its lead-in sound human and connected to the explanation above. (Tuple 6:53)
- **Keep reassurance close to the decision.** A testimonial near checkout can reduce doubt; style it larger/italic and desaturate the avatar so it supports without shouting. (WP Pusher 6:57)
- **Use plain, direct action labels.** If two buttons use conflicting labels, rename one to say what it actually does; simplify long button copy. (Bad About 10:43; Bad About 8:13)
- **Drop descriptions that merely repeat the title.** If most descriptions mirror their titles, make the description optional and de-emphasize it; keep "show more" inline with the title. (Bad About 2:13, 2:27)

## Adaptation notes (repository rules override the 2018 examples)

- **Sentence case over uppercase labels.** Bad About 3:36 recommends uppercase repeated labels with letter-spacing. This repository now requires sentence case for headings, labels, navigation, table headers, and buttons. Keep the underlying goal — repeated labels should read clearly and scan quickly — and achieve it with weight, color, placement, and spacing, not all-caps. Print-style drop caps/small caps are optional editorial accents only, not a reason to reintroduce uppercase labels.
- **14px minimum over 12px action links.** Resolute's "Apply new flag" example starts as a 12px corner action; the repository floor is 14px. Make the action discoverable with placement, bolder text, and an icon — not smaller type.
- **Compact density over 60px table rows.** WSS adds generous row padding (~60px) that suits a marketing pricing table; working documents use compact legal-brief density. Keep the transferable part — real table cells, aligned columns, and enough padding to breathe — without inflating decision documents.
- **Subtle gradients only.** Tuple uses a white-to-gray background gradient to avoid a muddy shadow. Repository guidance prefers flat color; if a gradient is needed, keep it a low-contrast two-stop within the same hue family.
- **No silent system-font default.** Resolute/Tuple choose a system stack deliberately for an app's load performance. That is a documented exception for internal or performance-sensitive tools; public/branded work still chooses a brand-matched family.
- **Pill badges are not a default.** Resolute uses a status pill and warns against pill tags for single non-removable flags. Combine that with the slop catalogue: tags/pills only when grouping, clickability, or changing status genuinely calls for them.
- **Contrast rules follow WCAG/current repo guidance.** Where a 2018 video uses an aesthetic contrast fix, apply the current thresholds: 4.5:1 normal text, 3:1 large text and UI controls, never color alone.
- **Icon sets stay established.** Specific paid icon sets mentioned in the videos are examples; use established libraries (Heroicons, Phosphor, Feather, Material) or the brand's own set, matched in weight and style.
- **Decorative numbering is out.** WP Pusher adds numbers to titles to create a sense of order. This repository rejects decorative section prefixes, list counters, and index numbers; build order and scannability with spacing, weight, and rules, keeping numbers only for real sequence or route context.
