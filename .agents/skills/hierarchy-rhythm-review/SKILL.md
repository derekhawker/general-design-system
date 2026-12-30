---
name: hierarchy-rhythm-review
description: Review a design's visual hierarchy and rhythm—primary/secondary/tertiary signals, spacing and type scales, repetition, palette discipline, alignment—and fix issues. Use when hierarchy or spacing feels off or before shipping.
---

# Hierarchy and Rhythm Review

Review the current design for visual hierarchy and rhythm — the two qualities that most distinguish "intentional" from "AI-generated" — and fix issues found. **Hierarchy guides the eye** (what gets looked at first, second, third); **rhythm makes the design feel intentional** (repetition with strategic variation). When they're right, the design feels effortless to scan.

The full catalogue of slop patterns, including numbering, density, and brand-mismatch tells, lives in [SLOP-EXAMPLES.md](../../../SLOP-EXAMPLES.md). Use it alongside this review. The shared UX guidelines with source timestamps live in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); verify hierarchy, spacing, alignment, table scanability, content, and consistency against the same standard the build skills apply on the first pass.

## Phase 1: Identify the surface

Review the HTML/CSS file the user just edited or asked about; otherwise the most recently modified design file; if unclear, ask. Read the file and its referenced styles, and note the medium (slide / page / mobile / dashboard) — the rules vary by context.

## Phase 2: Run two review passes

Run both passes **sequentially** against the file, collecting findings as you go before fixing.

### Pass 1: Hierarchy review

For every screen, slide, or major section:

1. **Primary / secondary / tertiary.** What should be looked at first, second, third? If you can't tell, the hierarchy is broken.
2. **Size.** Headings visibly larger than body; primary CTA larger than secondary actions. Flag similar content at very different sizes (inconsistent) and different-importance content at similar sizes (flat).
3. **Color.** Primary actions in saturated brand color, secondary in neutral, de-emphasized in light gray. Flag everything-same-color (no signal) and unimportant-elements-brightest (wrong signal).
4. **Weight.** Headlines bold, body regular, captions light — but weight is a tool, not a uniform rule. A large page title can be normal weight when size already carries the hierarchy; in a multi-line headline one line leads; keep section-title weight below important content titles. Flag everything-bold, everything-regular, and competing titles.
5. **Position.** Eyes start top-left (in LTR); the most important content belongs in prime real estate. Flag primary elements buried bottom-right.
6. **Density.** Loose spacing signals "pay attention," tight signals "supporting." Flag important content crammed while filler breathes — that's reversed.
7. **The 5-second test.** A first-time user should know what to look at and what to do within 5 seconds.
8. **Genre fit.** Does the skeleton come from the artifact's real-world form (shortlist, memo, dossier, comparison sheet) or from a generic landing page? Flag hero + card grid for documents and tools.
9. **Squint test.** At 25% zoom there should be one focal point and a readable rhythm — not a uniform grid of boxes.
10. **Copy weight.** Are labels doing the work, or are paragraphs restating the data and explaining the UI? Flag any line that restates a heading.
11. **Primary action discipline.** One primary action per screen; flag competing filled buttons. Destructive actions are not automatically loud red — if destructive isn't primary, demote it to a quiet secondary treatment and move it away from the title.
12. **Repeating chrome and semantics.** De-emphasize heavy headers, repeated per-row help icons, and notes that compete with the main task. Remove button styling from titles that aren't buttons, make links look like links, and give status values a checkbox/badge treatment rather than a removable pill-with-X when nothing is deleted.
13. **Active state without shift.** Active navigation should be visually distinct without changing weight in a way that nudges layout; use color, background, or border. Reserve accent color for the selected tab — don't rainbow-color every tab.
14. **Headings and titles.** The page title sits below the global bar and owns child links; heavy header chrome should be lightened. Each item title should state the point with its description quieter; dense data titles stay measured. Check against [UX-GUIDELINES.md](../../../UX-GUIDELINES.md) §2.
15. **Primary action color fallback.** If the brand color resembles a warning/disruptive hue (yellow or red), a dark neutral from the brand palette can carry primary actions while semantic hues stay reserved for warnings.

### Pass 2: Rhythm review

For the document as a whole:

1. **Spacing scale.** All padding/margin/gap values snap to a consistent scale (multiples of 4px or 8px). List the implicitly-used scale and flag outliers (`padding: 7px`, `gap: 13px`).
2. **Type scale.** Flag arbitrary sizes (`17px`, `23px` in a 16/20/24 design).
3. **Repetition.** Cards in a grid, list items, feature blocks share padding, gap, sizes, structure. Flag near-duplicates that are subtly different — identical or deliberately different, nothing in between.
4. **Strategic variation.** A long page or deck breaks its pattern occasionally (background shift, wider section, centered CTA). Flag total uniformity (monotonous) and every-section-different (chaotic).
5. **Palette discipline.** 3–5 colors plus tints/shades. Flag 8+ distinct colors, or slightly different blues/grays in different places.
6. **Section structure.** Sections visually distinguishable (background change, divider, padding shift) but consistently so. Flag no separation and too many separation styles.
7. **Alignment.** Flag elements off-grid by a few pixels — inconsistent margins rather than intentional offset.
8. **Repeated-label count.** One repeated pattern is rhythm; repeated labels inside every block (label + heading + bullets + note) is noise. Count the nested labels per block.
9. **Density match.** Decision documents may be dense and scannable; flag marketing-page whitespace around thin content, and flag dense prose where a table belongs. Flag airy modern-SaaS spacing in a working document — 48–64px gutters, 64px bars, 80px section bottoms, 28–32px row padding — and hero-sized headings (48px+). Compact legal-brief density means tight gutters, close row/section rhythm, and measured display headings; density comes from spacing, not smaller type.
10. **Legibility floor.** Flag every computed font size below 14px; 10–12px is always a defect and 13px is only for rare non-essential microcopy. Labels, navigation, metadata, and table headers are 14px minimum; dense table cells and secondary copy 15px; body copy 16px. When a larger size breaks a layout, widen the column, wrap, or stack — never shrink back.
11. **Case discipline.** Section headings, table headers, navigation, and labels belong in sentence case. Flag uppercase section headings, tracked uppercase eyebrows, and all-caps labels as AI-template tells; remove `text-transform: uppercase` unless the brand explicitly requires it.
12. **Numbering discipline.** Numbers imply sequence or priority. Flag decorative section prefixes (`01`–`07`), numbered counters on short bullet/question lists, and index numbers beside every candidate or row. Keep numbers only for real order or navigation context ("Candidate 3 of 4").
13. **Brand and reference fidelity.** Compare the artifact's families, weights, palette, and tone against the brand or reference it claims to follow. Flag loaded families the source does not use, drift to invented colors, or copied surface marks that fight the artifact's form; note what was intentionally skipped.
14. **Reading and form measure.** Keep paragraphs around 70–80 characters and application containers roughly 960–1024px wide. Flag inputs stretching across ultra-wide monitors, paragraphs narrower than their containers only because the container was shrunk, or oversized text blocks. Use input length as an affordance; size fields to the expected answer. If a paragraph is too wide, raising type size while lightening color is often better than narrowing one block alone.
15. **Grouping and separation.** Labels belong closer to their own field than to the next field; metadata/actions group with the content they describe; sections use labels, spacing, and light rules before adding borders. Remove redundant borders once spacing, a background shift, or a shadow already separates the surfaces.
16. **Alignment and anchors.** Indent text past leading icons so it shares a scanline; align inputs and buttons across sibling panels on the same x/y axes; use a full-width rule to anchor a detached right-aligned button or breadcrumb to the surrounding structure. Flag floating controls with no spatial attachment.
17. **Table scanability.** For comparable values, prefer a real table with aligned cells and row borders. Flag repeated labels inside every cell where a row-header/label column would do, section titles that aren't styled as distinct rows, mixed date formats, and table extensions that float unattached from the table.
18. **Consistency.** Match corner radii, border widths, icon set/weight, link styles, date formats, control heights (roughly 40–48px), reading/form widths, and form submit placement across sibling screens. When type size increases, spacing and control heights should rise with it; when border width increases, soften border color.
19. **Heading weight ladder.** Page titles, section titles, and item titles form a deliberate size/weight ladder; header-chrome titles are lighter than content titles; supporting descriptions are lighter than titles. Flag every heading at the same weight, bold secondary headline lines, or section labels matching the page title.
20. **Navigation orientation.** Group frequent and infrequent links with a rule; show item counts when sections hide expandable content; keep only the selected tab colored; make the active/current item obvious without layout shift.

## Phase 3: Aggregate and fix

Aggregate findings from both passes, then fix directly:

- Random spacing / font sizes → snap to the file's scale (define one — 4px or 8px multiples — if missing)
- Tiny type → raise to the floor (≥14px labels/meta, ≥15px dense tables, 16px body) and let the layout absorb the size; strip `text-transform: uppercase` from headings, labels, nav, and table headers
- Flat hierarchy → introduce contrast (bigger headlines, more prominent primary CTA, consistently neutral body)
- Reversed hierarchy → swap the signals (mute the loud unimportant element, reposition the buried primary)
- Monotony → introduce one strategic break; chaos → consolidate to the strongest pattern
- Over-padded modern spacing or giant display headings in a working document → tighten gutters, rows, section rhythm, and display sizes while keeping the type floor
- Over-numbering → drop decorative section/list/candidate prefixes; keep only meaningful route or sequence context
- Brand/font mismatch → use the source's actual families and palette; skip marks and chrome that don't fit
- Border soup → remove redundant borders; separate with spacing, a background shift, or one shadow; keep rules only where they structure
- Competing primary actions or loud destructive actions → keep one primary action, demote secondaries, and give non-primary destructive actions a quiet secondary treatment
- Cramped or stretched forms → divide long forms into labeled sections, place labels outside inputs, constrain widths/reading measure, and size fields to expected answers
- Floating controls or cramped panels → group related content, attach detached buttons/breadcrumbs with a full-width rule, align across sibling panels, and let spacing scale with type
- Table scan problems → use real aligned cells, move repeated labels to their own column, style section-title rows distinctly, and make "show more" extensions feel attached
- Inconsistent siblings → match radii, border widths, icon weight, link styles, date formats, control heights, and submit placement
- Competing or over-heavy headings → remove bold from the supporting headline line, lighten header-chrome titles, reduce section-title weight below item titles, and let size do the work on the page title
- Titles that only label → rewrite each point title to state the point, de-emphasize its description, and drop descriptions that repeat the title
- Rainbow tabs or warning-hue primaries → reserve color for the selected tab; use a dark neutral brand tone for primary actions when the brand hue reads as warning
- Sprawling Q/A or definition rows → use a two-column hierarchy with color/weight and a top rule to group each pair
- Navigation hiding content → add item counts, split frequent/infrequent links with a rule, and make the current location unmistakable without layout shift

For ambiguous cases, lean toward the more aggressive hierarchy — too-strong is easier to dial back than too-weak to dial up.

Summarize: issues found and fixed per category, judgment calls the user should review, open recommendations.
