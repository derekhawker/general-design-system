---
name: ai-slop-check
description: Review a design for generic AI-template visual tropes (gradients, emoji, default left-border cards, hand-drawn SVG, overused fonts, pure white/black, off-scale spacing) and fix them. Use when output risks reading as AI-generated or after a greenfield hi-fi build.
---

# AI Slop Check: Detect and Fix Generic AI Aesthetics

Review the current design for the visual tropes that signal "AI-generated template," and fix any found. These patterns read as default, not intentional — a design that looks like a hundred other AI outputs fails to look like the user's design.

Each rule is **positive-first**: the default to reach for, then the patterns to detect and replace. At write-time, bias toward the default; at review-time, scan for the detection patterns.

The full catalogue with tells, rationale, and replacements lives in [SLOP-EXAMPLES.md](../../../SLOP-EXAMPLES.md). Check every pattern there; the rules below are the standing checklist. First-pass defaults and replacements for hierarchy, color, surface, form, component, and consistency problems live in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); apply them while building and verify them here.

## Phase 1: Identify the surface

Review the HTML/CSS file the user just edited or asked about; otherwise files modified this session; if unclear, ask. Read the file and skim referenced CSS, tokens, and component files so you can resolve actual values.

## Phase 2: Single-pass review

Apply each rule below in a single pass — these patterns are obvious enough that parallel dispatch is overkill.

### 1. Gradients — flat or subtle, on-tone

**Default:** flat color from the design system, or a subtle on-tone two-stop gradient. Flat is almost always stronger.

**Detect & replace:** rainbow / 3+ color gradients; saturated purple-to-pink, orange-to-pink, or other "trendy" blends on heroes, buttons, or large surfaces; gradient overlays on imagery that don't improve legibility or hierarchy.

### 2. Emoji — functional or brand-driven only

**Default:** no emoji, unless the brand uses them in existing materials, the emoji is functional (status indicator, category marker), or the user asked.

**Detect & remove:** emoji prepending headlines, buttons, or list items (`🚀 Get Started`); repeated emoji filler (`🎉🎉🎉`); emoji bullets without meaning. If the layout relied on the emoji's visual weight, use a real icon (Feather, Material, Phosphor, Heroicons) or better typographic hierarchy.

### 3. Cards — shadow, thin border, or background separation

**Default:** subtle shadow, thin all-around border, or background separation. Reserve `border-left: 4px solid` for semantic emphasis (callouts, alerts, status).

**Detect & replace:** `border-radius: 12px` + `border-left: 4px solid` used as the *default* card style — this combination reads as "default SaaS template." Keep the left border only when it carries that semantic meaning, or when it comes from an existing design system you're matching.

### 4. Imagery — real, licensed, or honest placeholder

**Default, in order:** real photography (Unsplash, brand assets); professional illustration; honest placeholder — striped background with monospace label like `product shot (1200×800)`. A placeholder beats a bad illustration: it signals "asset needed" without pretending to be final.

**Detect & replace:** custom SVG illustrations of people, scenes, or concepts not drawn by a skilled illustrator; "AI-style" character art (giant heads, flat-color blobs, identical posing); placeholder-quality decoration presented as final.

### 5. Type — fonts chosen with intent

**Default:** a font matched to the brand's tone or the medium. With no brand, suggest 2–3 alternatives matching the design's tone (geometric, humanist, modern, classical) and let the user pick.

**Detect & question** bare use of Inter, Roboto, Arial, Fraunces, or bare system stacks as silent defaults. Keep them only if the brand specifies them or the user confirmed. Don't silently swap one generic for another.

### 6. Color — subtly toned whites and blacks

**Default:** whites and blacks toned to the palette — warm `#FFFAF0`/`#2D2118`, cool `#F5F7FA`/`#1F2937`, neutral `#FAFAFA`/`#1A1A1A`.

**Detect & replace:** exact `#FFFFFF` background with exact `#000000` text — harsh, cold, and unfinished.

### 7. Color values — trace to a token or harmonious palette

**Default:** every color traces to a design token, brand variable, or `oklch()`-derived palette (use `oklch()` to keep lightness and chroma consistent when building from scratch).

**Detect & consolidate:** colors that don't trace anywhere — five slightly different blues across one file means colors were invented inline.

### 8. Spacing — snap to a 4px or 8px scale

**Default:** spacing tokens (`--space-xs: 4px` through `--space-2xl: 64px`); multiples of 4 or 8 feel intentional.

**Detect & replace:** off-scale values (`padding: 7px 15px`, `margin: 18px`, `gap: 13px`) — they feel chaotic.

### 9. The tasteful-editorial template — also a default

**Default:** derive the visual language from the real artifact (shortlist sheet, bank memo, clinical label, board appendix, terminal). A strong grotesk or mono data face with one unexpected accent is often more specific than a serif.

**Detect & replace:** warm cream/oatmeal background + display serif (Newsreader, Playfair, Fraunces) + sage/pine/terracotta/copper accents + huge slogans + tracked uppercase eyebrows + monogram tiles + 2×2 bordered cards + pill badges. This is the current "refined" AI look and is as templated as neon gradients.

### 10. Landing-page shell on a non-landing artifact

**Default:** open on the working surface — content visible, controls secondary.

**Detect & replace:** hero headline, eyebrow, helper paragraph, card grid, and floating CTA wrapped around a tool, shortlist, dossier, or decision document. Use the native form: ledger rows, table, split view, index + detail.

### 11. Meta-copy and decorative language

**Default:** labels and facts. Put reasoning in source comments or a separate note, never in the client-facing artifact.

**Detect & remove:** UI instructions ("choose a lens to…"), design rationales, defensive notes ("annotated, never hidden or ranked"), rhetorical polish, repeated "as stated" disclaimers, and boilerplate labels ("Why meet", "Three highlights", "Read through…"). One statement per fact; no sales copy about the design.

### 12. Uniform cardification

**Default:** hierarchy that reflects decision weight; dense rows or a sheet when items are comparable.

**Detect & replace:** equal bordered cards for unequal content; every block wrapped in a card with a repeated label-heading-bullet recipe; grids of boxes where a table or list would scan faster.

### 13. Tiny type — readable floor

**Default:** 16px body; 15px dense tables and secondary copy; 14px minimum for labels, navigation, metadata, and table headers. If content will not fit, change the layout.

**Detect & replace:** any computed font size below 14px; 10–12px labels or metadata; 13px navigation, table cells, or essential copy; shrinking type instead of widening, wrapping, or stacking content.

### 14. Uppercase headings and labels

**Default:** sentence case for section headings, table headers, navigation, buttons, and labels; hierarchy from size, weight, color, and position.

**Detect & replace:** uppercase section headings, tracked uppercase eyebrows, all-caps nav items, table headers, buttons, and labels (`text-transform: uppercase` with wide letter-spacing). This is a stock AI-design tell and slows reading. Keep capitals only for acronyms or an explicit brand rule.

### 15. Over-numbering

**Default:** unnumbered headings, lists, and names. Use a number only when it carries real sequence or navigation context ("Candidate 3 of 4", a genuine step order).

**Detect & replace:** decorative `01`–`07` section prefixes, numbered counters on short question or bullet lists, and index numbers beside every candidate or row in sidebars and summary tables. They imply order and priority that do not exist and add dashboard-style noise.

### 16. Over-padded modern layout and giant headings in working documents

**Default:** compact density suited to the artifact — tighter gutters and rows, measured display sizes, content near the top. Working documents (shortlists, dossiers, memos, briefs) should feel dense and scannable, not airy.

**Detect & replace:** 48–64px gutters, 64px bars, 80px section bottoms, 28–32px row padding, or 48–70px hero/display headings in a decision document. Tighten spacing and headings; keep the 14px type floor.

### 17. Brand and font mismatch, surface-level reference copying

**Default:** when aligning to a brand or reference site, extract its exact families, weights, palette, and tone. Borrow what fits the artifact's form and skip the rest.

**Detect & replace:** loading or assigning families the brand does not use; importing the reference's logo/monogram/photography/uppercase habits/heavy chrome into a document where they fight the job; palette drift to invented blues or warm tones. Record what was borrowed and what was deliberately skipped.

### 18. Border soup

**Default:** separate elements with one mechanism — spacing, a subtle background shift, a light rule, or a shadow. Borders only where they structure (form sections, table rows/headers, attached extensions).

**Detect & replace:** containers stacking a border plus shadow plus background switch; dividers repeated between every section when spacing labels already group content; cards trapped in outlines because the layout never considered surface hierarchy. Remove redundant borders; if a card needs depth, replace the outline with a subtle layered shadow.

### 19. Competing primary actions and loud destructive actions

**Default:** one primary action per screen; secondary actions outlined/ghost; destructive actions quiet unless destructive is the screen's primary job.

**Detect & replace:** two or more filled, saturated buttons competing; a warm-colored secondary button still pulling more than the primary; a non-primary delete/disconnect action in loud red near the title; destructive actions placed where accidental activation is easy. Demote competing actions, give non-primary destructive actions a quiet secondary treatment with an icon, and separate them from the title.

### 20. Opacity-derived neutrals and failing sampled colors

**Default:** a fixed neutral scale with roles (primary text, secondary text, icons, borders) and verified contrast-safe brand/semantic variants.

**Detect & replace:** grays made with reduced opacity over varied backgrounds so the perceived gray changes by surface; mixed cool/warm/true gray families in one UI; raw sampled brand colors used with white text or as status colors without checking contrast; white text on orange/green failing WCAG. Replace with fixed neutral tokens and darken/shift hues or use a light tinted background with saturated dark text.

### 21. Repeated chrome, labels, and help

**Default:** one shared help entry, concise section labels, and de-emphasized chrome so content leads.

**Detect & replace:** the same help icon repeated on every row; repeated nested labels that restate content; a heavy header or bright note that competes with the main task; repeated status indicators duplicated across the page. Consolidate help into one place, lighten repeating chrome, and de-emphasize secondary notes beneath the action they support.

### 22. Misleading component semantics

**Default:** a title looks like a title, a link looks like a link, a button looks like a button, and a status looks like status.

**Detect & replace:** titles styled as buttons; links with no link treatment or no external-link cue when navigating away; a single non-removable flag styled as a pill with an X (implying deletion when the action archives); active navigation that shifts layout by switching bold weight. Use checkbox/status/badge treatments for status, add link cues, and use color/background/border for active states.

### 23. Over-bold or competing headings

**Default:** a clear size-and-weight ladder — page title strong enough to orient, one line of a multi-line headline leading, section labels lighter than item titles, supporting descriptions quieter than titles, dense-data titles restrained.

**Detect & replace:** every heading large and bold; both lines of a headline bold; a section title and its content title fighting at the same size/weight; a heavy header-chrome title pulling focus from content; huge chart/table titles; generic item titles that label but don't state the point while their descriptions carry all the meaning. Lighten header/section titles, remove bold from supporting lines, reduce dense-data title size, and rewrite point titles so descriptions can support rather than compete.

### 24. Rainbow tabs and selected-state color chaos

**Default:** one accent marks the current selection; tabs and nav items otherwise share a neutral treatment. A selected tab may carry a small top accent rule.

**Detect & replace:** every tab a different color; saturated tab colors competing with the page's data; color doing decoration rather than selection. Neutralize unselected tabs and reserve color for the active tab.

### 25. Warning-hue primary action

**Default:** primary action color fits the brand and reads as action, not alarm. When the brand color is yellow or red, use a dark neutral from the brand palette for primary actions and keep warning hues for actual warnings.

**Detect & replace:** a yellow/red brand primary that makes the main CTA look like a warning; white text on a saturated warning-colored button failing contrast; semantic warning styling on the page's primary button.

## Phase 3: Fix and summarize

Apply fixes directly. Where multiple options are reasonable (e.g., which non-Inter font), pick the most defensible default and note it so the user can override. Summarize: tropes found by category, fixes applied, open questions for the user.
