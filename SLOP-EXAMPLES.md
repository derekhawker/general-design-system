# Slop examples

A shared catalogue of the patterns that make a design read as generated or templated. Review skills and the system prompt reference this file; add new examples here first, then wire the check into the relevant skill. The positive first-pass defaults for hierarchy, layout, typography, color, forms, surfaces, navigation, tables, content, and responsiveness live in [UX-GUIDELINES.md](UX-GUIDELINES.md); apply those while building and use this catalogue as the detection checklist.

Each entry gives the tell, why it fails, and the replacement. Detection is not a guess about intent — if the rendered output matches a tell, fix it or record why the brand genuinely calls for it.

## Genre and shell

### Landing-page shell on a decision document

**Tell:** a hero headline, eyebrow, helper paragraph, card grid, and floating CTA wrapped around a shortlist, dossier, memo, comparison, or tool.

**Why it fails:** the reader came to compare and decide. A marketing shell buries the working surface and signals the designer reused a template.

**Replace with:** the artifact's native form — ledger rows, tables, an index + detail sheet, a dense working document. Open on the content; keep controls secondary. A shortlist should read as a shortlist, not a product launch.

### Gimmick controls

**Tell:** "lens" toggles that re-annotate or re-rank candidates, a compare tray that duplicates the comparison view, fake filters that change copy rather than data, or a novelty control with no decision job.

**Why it fails:** it adds chrome and state without helping the reader decide. Often it hides the content behind an extra click.

**Replace with:** the direct view. Show the comparison by default; use column toggles only to narrow the set. Put the committee's priorities in the mandate once, not in a filter that rewrites every sentence.

## Template and visual language

### Tasteful-editorial template

**Tell:** warm cream or oatmeal ground, display serif headline, sage/pine/terracotta/copper accents, tracked uppercase eyebrows, monogram tiles, pill badges, and a 2×2 grid of bordered cards.

**Why it fails:** it is the "refined" AI default. The cream/serif/copper combination reads as generated sophistication even when the content is a working document.

**Replace with:** a visual language derived from the actual reference artifact and brand. If a serif is chosen, name why the subject needs an editorial or historical voice. Square edges, rules, and tables often fit decision documents better than editorial softness.

### Uniform cardification

**Tell:** every block wrapped in an equal bordered card with the same label-heading-bullets-note recipe, even when items carry unequal decision weight.

**Why it fails:** equal containers flatten hierarchy and turn a scannable sheet into a pile of boxes.

**Replace with:** rows, tables, or a sheet when items are comparable. Reserve cards for genuinely independent units. Let the most decision-relevant material breathe more than the supporting detail.

### Grid where a table fits

**Tell:** a 2×2 or 3×2 grid of boxes for parameters, exposures, or facts that share the same fields.

**Why it fails:** grids hide row/column alignment and make side-by-side scanning harder.

**Replace with:** a real table with consistent columns, or a definition list when there is one subject.

### Repeated nested labels

**Tell:** every block repeats label + heading + subheading + bullets + footnote ("Why meet", "Three highlights", "Read through…").

**Why it fails:** one repeated pattern is rhythm; four is noise. The labels restate what the heading and content already say.

**Replace with:** the smallest label the content needs. Delete labels the content makes obvious.

### Brand and font mismatch

**Tell:** the artifact loads or assigns a family the brand does not use; the palette drifts to invented blues or warm tones while the brand is cool navy; type weights and casing ignore the source.

**Why it fails:** the work looks adjacent to the brand rather than part of it. The mismatch is visible immediately to anyone who knows the site.

**Replace with:** extract exact families, weights, hex values, and tone from the brand source. Use only what the brand actually uses. If replacing a family at the user's direction, choose one the brand already loads.

### Surface-level reference copying

**Tell:** copying the reference's logo/compass mark, photography, uppercase labels, or heavy header bar into a document that needs a different form — or copying a generic impression of the reference instead of its actual choices.

**Why it fails:** it imitates skin, not structure, and drags in patterns that fight the artifact.

**Replace with:** borrow what fits the artifact (palette family, type pair, a rule treatment) and deliberately skip decorative marks, imagery, casing habits, and chrome that do not serve the job. Record what was skipped and why.

### Border soup

**Tell:** a container stacks a border plus a shadow plus a background switch; dividers repeat between every section; every card is trapped in an outline because surface hierarchy was never decided.

**Why it fails:** the eye gets multiple competing separation signals, and the layout reads busy even when spacing is fine. Borders add weight without adding clarity.

**Replace with:** one separation mechanism per relationship — spacing, a subtle background shift, a light rule, or a shadow. Remove borders once labels and spacing group content; keep rules only where they structure (form sections, table rows/headers, attached extensions).

### Misleading component semantics

**Tell:** titles styled as buttons; links with no link treatment or external-link cue; a single non-removable status styled as a pill with an X; a destructive action styled like the primary action; active navigation that switches bold weight and nudges layout.

**Why it fails:** users misread what is clickable, what is a status, what is dangerous, and where they are. Semantics and hierarchy get inverted.

**Replace with:** make each element read as its role. Titles look like titles, links look like links, buttons look like buttons. Use checkbox/status/badge treatments for status, give non-primary destructive actions a quiet secondary treatment, and show active navigation with color/background/border instead of a layout-shifting weight change.

## Type and case

### Tiny type

**Tell:** 10–12px labels, metadata, or body copy; 13px navigation, table cells, or essential copy; shrinking type to make a layout fit.

**Why it fails:** unreadable for many clients, and shrinking type trades legibility for a layout that should change instead.

**Replace with:** 16px body, 15px dense tables and secondary copy, 14px minimum for labels, navigation, metadata, and table headers. If content will not fit, widen the column, let it wrap, or stack it.

### Uppercase headings and labels

**Tell:** tracked uppercase eyebrows, uppercase section headings, all-caps navigation, table headers, buttons, or labels; `text-transform: uppercase` with wide letter-spacing.

**Why it fails:** a stock AI-design tell that slows reading and adds noise. Sentence case carries hierarchy better through size, weight, color, and position.

**Replace with:** sentence case everywhere except acronyms or a brand rule that explicitly requires capitals. Do not fake importance with casing.

### Giant display headings in working documents

**Tell:** 48–70px slogans or hero-sized candidate names in a shortlist, dossier, memo, or comparison sheet.

**Why it fails:** it borrows landing-page scale, pushes working content below the fold, and makes a decision document feel like a poster.

**Replace with:** measured display sizes suited to a working sheet — roughly 28–45px for the primary heading, smaller for section titles — so the first rows and facts stay visible.

### Over-bold or competing headings

**Tell:** every heading large and bold; both lines of a multi-line headline bold; a section title and its content title both heavy; a header-chrome title pulling focus from content; oversized chart/table titles; generic item titles whose descriptions do all the explaining.

**Why it fails:** when everything shouts, the reader cannot see which title leads or where the content begins. Weight inflation flattens hierarchy instead of creating it.

**Replace with:** a deliberate heading ladder. Let size do the work on the page title, remove bold from supporting headline lines, keep section labels lighter than item titles, lighten heavy header titles, shrink dense-data titles, and rewrite point titles so descriptions can stay quiet.

### Weak point titles and repeated descriptions

**Tell:** an item title is a generic label or a full sentence mirrored by its description; descriptions repeat the title or carry the meaning the title should.

**Why it fails:** scanning fails — the reader has to read the description to know the point, while two similar phrases compete for attention.

**Replace with:** a clear, short title that states the point; move the old sentence into supporting detail and de-emphasize it. Drop the description when it repeats the title; keep "show more" inline with the title.

## Layout and rhythm

### Over-generous modern padding and whitespace

**Tell:** 48–64px gutters, 64px top bars, 80px section bottoms, 28–32px row padding, and airy gaps throughout a working document. The layout feels like modern SaaS marketing regardless of palette.

**Why it fails:** decision documents are scanned and compared; excess whitespace pushes rows apart, hides context, and makes the sheet feel thin and generic.

**Replace with:** classical legal-brief compactness: tight gutters (16–32px by breakpoint), 56px top bar, compact row and table cells, close section rhythm, smaller display headings. Keep the 14px type floor; density comes from spacing, not smaller type.

### Over-numbering

**Tell:** decorative `01`–`07` section prefixes, numbered list counters on short question or bullet lists, candidate index numbers beside every name in the sidebar and shortlist, step numbering on content that is not a sequence.

**Why it fails:** numbers imply order and priority that do not exist. Repeated index prefixes add visual noise and mimic a generic dashboard.

**Replace with:** unnumbered headings with rule or spacing hierarchy; plain bullets or short rules for lists; candidate names without index prefixes. Keep numbers only when they carry real navigation context, such as "Candidate 3 of 4" or an ordered process where sequence matters.

### Competing primary actions and loud destructive actions

**Tell:** two or more filled, saturated buttons competing on one screen; a warm-colored secondary button pulling more than the primary; a non-primary delete/disconnect action in loud red close to the title.

**Why it fails:** every action loses weight, and dangerous actions invite accidental clicks while the real primary action is diluted.

**Replace with:** one primary action per screen; demote secondary actions to outlines/ghosts. Destructive actions are quiet secondary treatments unless destructive is the primary job; move them away from the title and confirm their destination.

### Repeated chrome, labels, and help

**Tell:** the same help icon repeated on every row; nested labels restating the content; a heavy header or bright note competing with the main task; status indicators duplicated across the page.

**Why it fails:** repetition turns one useful cue into noise and pushes the working content into the background.

**Replace with:** consolidate shared help into one place, lighten repeating chrome, de-emphasize secondary notes beneath the action they support, and keep one global status indicator instead of duplicates.

### Off-scale spacing

**Tell:** arbitrary margins and paddings (`7px`, `13px`, `18px 22px`) with no system.

**Why it fails:** the eye reads the inconsistency as carelessness.

**Replace with:** a documented spacing scale (4px or 8px base) and tokens. Repeated rhythm is fine; random values are not.

## Color and decoration

### Gradients

**Tell:** rainbow or three-stop gradients, saturated purple-to-pink or orange-to-pink blends, decorative overlays that do not improve legibility.

**Replace with:** flat color from the design system, or at most a subtle two-stop on-tone gradient.

### Emoji

**Tell:** 🚀 / 📈 / ✅ prepended to headings, buttons, or lists for color; emoji filler.

**Replace with:** none unless the brand uses them or the symbol carries real status meaning. Use a real icon or typographic hierarchy instead.

### Default left-border cards

**Tell:** `border-radius: 12px` plus `border-left: 4px solid` as the default card treatment.

**Why it fails:** it is the default SaaS card and reads as template output.

**Replace with:** subtle shadow, thin all-around border, rule-separated rows, or background contrast. Keep a left border only for semantic emphasis (callout, alert, status) or an existing system rule.

### Hand-drawn SVG

**Tell:** custom SVG illustrations of people, scenes, or abstract concepts that are not professionally drawn.

**Replace with:** real photography, professional illustration, established icon sets, or an honest placeholder that marks the missing asset.

### Overused default fonts

**Tell:** Inter, Roboto, Arial, Fraunces, or bare system stacks used without a brand reason.

**Replace with:** a family chosen for the brand or subject; when there is no brand, propose options and let the user pick. Do not swap one default for another silently. A system stack chosen deliberately for an internal or performance-sensitive app (no webfont download) is acceptable when documented as a decision.

### Pure white and pure black

**Tell:** exact `#FFFFFF` background with exact `#000000` text.

**Replace with:** subtly toned whites and blacks matched to the palette (for example cool `#F2F4F6` / `#1B2229` or neutral `#FAFAFA` / `#1A1A1A`).

### Invented colors

**Tell:** five slightly different blues or grays that trace to no token, brand variable, or palette rule.

**Replace with:** exact brand values or a small token set; use `oklch()` for consistent lightness and chroma when building from scratch.

### Opacity-derived neutrals

**Tell:** grays built from reduced opacity over varied backgrounds, or unrelated cool/warm/true gray families mixed in one UI.

**Why it fails:** the same opacity looks like a different gray on every surface, so hierarchy and tone drift unconsciously.

**Replace with:** a fixed neutral scale with explicit roles (primary text, secondary text, icons, borders) and a tone tied to the brand hue. If tinting, increase saturation slightly as grays darken.

### Failing sampled brand colors

**Tell:** raw sampled brand colors used with white text or as status colors without checking contrast; white text on orange/green; dark alert bars with white text that fail.

**Why it fails:** brand extraction without context testing produces illegible text and inaccessible controls.

**Replace with:** verify every foreground/background pair. Darken or shift hue for accessible variants; for hard hues (orange, yellow, green) use a light tinted surface with saturated dark text/icons; prefer soft-tinted alerts with dark text.

### Rainbow tabs

**Tell:** every tab has a different accent color; saturated tab colors compete with the data below; selection is hard to pick out.

**Why it fails:** color is doing decoration instead of state. When all tabs are colorful, none reads as selected and the content loses focus.

**Replace with:** keep unselected tabs neutral and reserve accent color for the selected tab — or a small accent rule at its top. If playfulness is part of the brand, keep it as a controlled hint, not a full color row.

### Warning-colored primary action

**Tell:** yellow or red brand primary used on the main CTA, making action look like alarm; white text on a saturated warning-colored button failing contrast.

**Why it fails:** warning and destructive associations override hierarchy, and the CTA can fail contrast exactly where action matters most.

**Replace with:** use a dark neutral from the brand palette for primary actions when the brand hue is warning-like (yellow/red), and reserve warning hues for actual warnings. Keep the brand hue in logos, accents, or highlights instead.

## Copy

### Meta-copy, instructions, and defensive notes

**Tell:** lines that explain the page or the design: "Choose a lens to see how each candidate reads…", "Candidates are annotated, never hidden or ranked", "Start with each summary; open the dossier when you want the evidence."

**Why it fails:** the reader wants facts and decisions, not a tour of the interface or a defense against imagined criticism.

**Replace with:** the fact or label itself. Keep rationale in source comments or a separate note, never in the client-facing artifact.

### Filler and boilerplate labels

**Tell:** "Why meet", "Three highlights", "Read through…", "The closest match to the margin agenda" with no evidence, or any sentence whose deletion loses no fact.

**Replace with:** labels and facts. One sharp sentence beats a polished paragraph. If a line only restates the heading, cut it.

### Rhetorical symmetry and marketing tone

**Tell:** slogans and balanced antithesis ("Four candidates. One decision."), em-dash cadence, invented sophistication, calling a shortlist "a decision" or a table "an experience."

**Replace with:** domain language. Use plain nouns and verbs from the work: shortlist, scope, evidence, reimbursement, mix, sites.

### Repeated disclaimers and duplication across views

**Tell:** the same "mock file" or "figures as stated" caveat repeated on every card and section; the same fact duplicated across summary, dossier, and comparison without condensing.

**Replace with:** state the caveat once where it matters — a footer note, terms section, or label on the supplied figures — and keep the sharpest version of repeated facts.

## Quick review checklist

- [ ] Opens on the working surface, not a landing-page shell
- [ ] Native form: rows, tables, sheet, index + detail — not cards where a table fits
- [ ] No gimmick lens, tray, or filter doing a decision's job
- [ ] One primary action per screen; destructive actions quiet unless primary
- [ ] Elements read as their role: titles, links, buttons, status badges, active nav
- [ ] Direction derived from the brand/reference; skipped elements recorded
- [ ] One separation mechanism per relationship; no border soup
- [ ] Type: 14px floor, 15px dense copy, 16px body; no shrink-to-fit
- [ ] Sentence case headings, labels, nav, table headers, buttons
- [ ] Measured display sizes suited to a working document
- [ ] Heading weight ladder: one title leads; section titles lighter than item titles; descriptions quieter than titles; no competing bold titles
- [ ] Compact spacing; no modern SaaS padding in a working document
- [ ] Reading/form measure constrained; labels outside inputs; fields sized to expected answers
- [ ] Numbers only for real sequence or navigation context
- [ ] Flat on-tone color, tokenized values, no pure white/black
- [ ] Fixed neutral scale with roles; verified contrast-safe brand/semantic colors
- [ ] Selected tab only carries accent color; warning-hue brands use a dark neutral for primary actions
- [ ] Help and repeated chrome consolidated; no repeated help icons or labels
- [ ] Titles state the point; descriptions support without repeating; every line carries a fact, number, named source, or decision cue

## Case study: pharmacy CFO candidate review

The v1 build hit several of these at once: a hero-led landing shell for a hiring-committee decision document; the tasteful-editorial cream/serif/copper/eyebrow/monogram/2×2-card template; meta-copy and defensive notes; a "mandate lens" control and compare tray; uniform card grids; missing 14px floor; and uppercase micro-labels. v2 replaced the shell with a shortlist sheet, direct comparison, and dossiers. v3 raised the type floor, removed uppercase, and fixed the shell. Later passes removed decorative section/list/candidate numbering, cut padding and display sizes to a compact legal-brief density, and swapped Montserrat for Lora so the type set matched Truenorth's actual site.
