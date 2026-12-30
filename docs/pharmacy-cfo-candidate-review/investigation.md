---
layout: default
title: "Concept investigation — Pharmacy CFO candidate review"
---

# Concept investigation: client-facing pharmacy CFO candidate review

[Open the candidate review experience](./index.html) · [All design artifacts](../)

Prepared for the ticket "Design a client-facing pharmacy CFO candidate review experience". Desk research conducted December 2026.

## Question

A pharmacy company is hiring a CFO. Its search committee needs to meet several candidates, form a first impression of each in seconds, and dig into evidence when a candidate earns a second look. The review needs to support a live client session and self-guided follow-up. What format, key parameters, and comparison model serve that job?

## What the evidence says

1. **The summary is the decision gate; the dossier is the defense.** Executive search guidance separates the one-page candidate profile from the multi-page dossier. The summary answers "Should I meet this person, and why?"; the dossier carries career detail, evidence, and reference material. Clients often stop at the summary, so it must stand alone. ([TalentVeil](https://talentveil.com/blog/executive-search-candidate-report), [Formatix](https://formatix.ai/blog/executive-search-documents-guide))
2. **A consistent template matters more than any single profile.** Across one shortlist, clients compare writing and polish as much as candidates. A fixed structure — recommendation, scope, evidence, assessment, cautions, logistics — keeps the comparison honest. Facts the candidate supplied but the firm has not verified should be labelled "as stated." ([TalentVeil](https://talentveil.com/blog/executive-search-candidate-report))
3. **Shortlists are assessed against a shared scorecard, and comparison is standard at the shortlist meeting.** CFO searches use six common assessment areas; search firms increasingly ship a shortlist deck with side-by-side comparison and an explicit recommendation alongside the evidence. ([Y Scouts](https://yscouts.com/cfo-executive-search-process-fees-timeline), [Formatix](https://formatix.ai/blog/executive-search-documents-guide), [Pacific Executive Search](https://pacificexecutives.com/gLanding/exclusive-cfo))
4. **Pharmacy CFO mandates are dominated by reimbursement complexity and margin execution.** Current pharmacy finance pressure sits in specialty drug economics, PBM and payer contracting, reimbursement timing, revenue-cycle leakage, 340B/contract-pharmacy oversight, labor and input costs, and capital for automation or consolidation. A credible shortlist has to show evidence against those levers, not generic cost-cutting. ([OneDigital](https://onedigital.com/en-US/articles/Getting-Pharmacy-Spend-Under-Control-A-CFO-Guide-to-Margin-Protection), [Deloitte](https://deloitte.com/us/en/insights/industry/health-care/healthcare-finance-margin-execution.html), [Oliver Wyman](https://oliverwyman.com/our-expertise/perspectives/health/2026/apr/how-hospitals-can-drive-margin-growth-pharmacy.html), [Prochant](https://prochant.com/resources/three-takeaways-from-nasp-inspire-2026-technology-margins-and-the-pressure-to-scale))
5. **Board, lender, and investor scrutiny shapes the CFO brief.** Capital strategy, refinancing, transaction readiness, and board reporting sit alongside operations in CFO assessment criteria. For a private or PE-backed pharmacy, sponsor reporting and buy-and-build integration experience are differentiators. ([Y Scouts](https://yscouts.com/cfo-executive-search-process-fees-timeline), [The Pragmatic CFO](https://thepragmaticcfo.com/how-pe-buyers-evaluate-cfo-candidates))

## Format comparison

| Format | Strength | Failure mode for this brief | Verdict |
| --- | --- | --- | --- |
| Slide-style deck | Presenter control; familiar in a partner-led session | Dossiers get flattened into dense slides; clients cannot self-serve after the meeting; comparison is static | Use only as a fallback or export |
| Self-guided interactive web | Progressive disclosure; live filtering, selection, and comparison; shareable link | A presenter can lose the room if the interface becomes the show | Strong base, but needs presenter-friendly pacing |
| Presenter-led hybrid | Partner walks the summary grid, opens a dossier only when asked, then compares a chosen pair | Requires the interface to work both at a glance and under exploration | **Recommended** |

**Decision: presenter-led hybrid, built as one self-contained HTML experience.** The shortlist is a working sheet of four ledger rows, readable on one laptop screen, with a fixed top context bar and a fixed left file menu for switching views and candidates. Dossiers open in place; comparison is layered so the presenter can show either a half-minute snapshot or a full evidence matrix. The same file works unattended before or after the meeting.

## Key parameters and placement

For a pharmacy CFO search, the committee needs to read these dimensions in order:

- **At the shortlist row (four compact parameters per candidate):** current scope (revenue / EBITDA / footprint), sector, pattern, and timing. These sit beside the short case statement and three facts — enough to decide who to open.
- **In the dossier:** add capital and governance, team and systems, compensation as stated, and a pharmacy-finance exposure grid (core / working / limited across eight domains).
- **In comparison:** the same parameters and exposure rows form a matrix, so the row order matches the mental model built on the shortlist. All candidate-supplied figures are labelled "as stated" once and in the dossier terms.

## Comparison model

Comparison is wanted, but it should not turn the first view into a spreadsheet. The design uses:

1. **Direct comparison, no selection tray.** The Compare view shows all four candidates side by side by default. Compact column toggles narrow to two candidates; at least two stay visible. Visibility and depth survive reloads.
2. **Layered matrix.** Snapshot shows case, three facts, key parameters, pharmacy-finance exposure, main watch-out, and first interview question. Full record adds evidence summaries, terms, all watch-outs, diligence plan, and all questions.
3. **Honest rows.** Watch-outs and diligence are first-class rows, not buried in an appendix.
4. **No lens gimmick.** Committee priorities sit in the mandate header once; candidates are not re-annotated or ranked by a filter that changes a sentence.

## Presentation and aesthetic direction

Working shortlist sheet: reference artifacts are a retained-search binder, a pharmacy label, and a finance working paper. Square edges, rule-separated rows and tables instead of cards; no stock headshots, monograms, serif editorial voice, or marketing hero.

**Truenorth alignment.** The visual language borrows a few choices from Truenorth Executive Search so the artifact sits comfortably beside the firm's site without copying it: Truenorth navy `#1D3E61` as the accent, a cool pale grey ground `#F2F4F6` with near-white surfaces and deep slate ink `#1B2229`, and a dark slate footer `#3E4954` with light text. Typography uses the same two families the site loads — Lora for headings, labels, and figures, Source Sans Pro for body copy and tables. The double rule from Truenorth's header moves to the right edge of the fixed left file menu — a 4px ink bar, 1px light gap, and 1px ink hairline — leaving the top context bar thin. Skipped: the logo/compass mark, archival photography, uppercase labels, and the heavy black top-header bar.

**Shell.** Fixed top context bar (brand, current view or candidate, file meta) and fixed left file menu (Views: Shortlist, Compare; candidates by name with active state). Main content and footer sit in the offset shell. Under 1024px the left menu becomes an off-canvas drawer with a scrim, close button, focus trap, Escape/scrim/link dismissal, and focus return to the Menu button.

**Density.** Classical legal-brief compactness: 32px gutters (24px tablet, 16px small mobile), 56px top bar, 248px menu, compact row and table padding, close section rhythm, and measured display headings. Body line-height is 1.45. Density comes from spacing, not smaller type.

**Numbering.** No decorative numbering: section headings carry no `01`–`07` prefixes, lists are unnumbered, and candidate rows and menu entries carry no index numbers. The only remaining number is route context — "Candidate 3 of 4" — which tells the reader where they are in the shortlist.

**Typography.** Hard floor 14px for labels, navigation, metadata, and table headers; 15px dense tables and secondary copy; 16px body; 18px evidence titles, case summaries, and stat values. All visible text uses sentence case — no uppercase section headings, eyebrows, labels, nav items, or buttons. All-caps is removed from the stylesheet; hierarchy comes from size, weight, color, and rules.

Revisions after the first build: removed the cream/serif/copper editorial theme, hero slogan, monogram cards, mandate lens, and compare tray; replaced them with the shortlist sheet, dossier sections, exposure grid, and side-by-side matrix. Added a `copy-audit` skill and tightened the system prompt/skills against the same failure modes. Then replaced the dossier-only rail and uppercase micro-labels with the fixed app shell and readable type floor, and recorded minimum-font-size and sentence-case rules in `system-prompt.md` and the review/aesthetic skills. Aligned colors, typography, footer, and the menu double rule with Truenorth's existing visual language while keeping the working-sheet structure distinct, and swapped Montserrat for Lora so the type set matched the families Truenorth loads. Finally tightened spacing to a classical legal-brief density and removed decorative section, list, and candidate numbering. The shared slop catalogue lives in `SLOP-EXAMPLES.md` and is referenced by `system-prompt.md` and the review/aesthetic skills.

**UX guidelines pass.** Applied the guidelines in `UX-GUIDELINES.md` to the working sheet: capped dossier prose and evidence copy to roughly a 70-character reading measure; added a right-edge overflow fade and keyboard-focusable region to the horizontally scrollable record table, and a matching scroll cue/cue state to the compare matrix; hid the desktop dossier's duplicate "Candidate N of 4" top-row kicker (kept on mobile where the top bar context is hidden); added focus-within row highlighting on the shortlist; explained why column toggles are locked with a title; consolidated icon stroke weight at 1.5. A heading pass followed after re-auditing the transcripts: capped the dossier primary heading at the working-sheet display scale (2.8rem/44.8px) so it matches the shortlist and compare headings, and reduced section titles from Lora 700 to 600 so evidence item titles remain the dominant content-level titles while page structure stays quieter. No palette, type family, density, or shell changes were needed—the existing design already follows the guidelines' sentence-case, 14px floor, fixed-neutral, real-table, and single-rule principles.

## Annotation notes

**Approach.** Annotation notes are agency marginalia attached to a page element. Each annotated element—the shortlist mandate and the dossier's Record, Evidence, exposure, Terms & scope, and Watch-outs sections—wraps its content and a hidden `<aside class="note-drawer">` in a `.note-layout`. A compact "Note" anchor sits in the section heading with the note's id in `aria-controls` and its open state in `aria-expanded`. Clicking the link does not navigate: the controller opens that note beside the section, sets `aria-expanded`, and leaves the hash route intact. Notes are hidden by default in the markup.

**Decisions on the open questions.**

- **Section-owned, page-coordinated drawer.** The drawer's markup belongs to the annotated section, so it sits directly beside that element and following sections move down with it. Only one note is open at a time; selecting another link closes the previous note and opens the new one. Clicking the active link toggles it closed.
- **Closing and focus.** The drawer closes from its close button, Escape, a second click on its link, or a route change. Escape closes an open note before route-level Escape returns to the shortlist. Closing from the button or Escape returns focus to the triggering note link.
- **Height matching.** On desktop the open layout is a two-column CSS Grid: content on the left, a 288px note column on the right. JavaScript measures the note against the left content and adds bottom padding to `.note-content` when the note is taller, so the left side matches the note's height. A `ResizeObserver`, window resize, and `document.fonts.ready` keep the padding in sync after reflow.
- **Narrow viewports.** Below 1240px viewport width the open layout stacks into one column: the note becomes a full-width panel beneath its annotated content, and synthetic bottom padding is cleared. The 1240px breakpoint accounts for the 248px file menu still occupying the desktop shell above 1024px.

**Supporting technology.** No framework or build step: the pattern uses semantic `<aside hidden>` elements, ordinary anchors intercepted by the existing click handler, CSS Grid and the existing color/type tokens, and a small vanilla-JS controller (`openNote`, `closeNote`, `syncNoteHeights`). Note copy lives in one `ANNOTATIONS` object and renders only when its view renders. The drawer enters with a 200ms fade/slide that the existing reduced-motion rule disables. The visible heading label stays in the existing Lora 14px label style, and all interactive targets are at least 44px.

## Evaluation gate

The ticket's acceptance checks are observable:

- Four mock candidates appear as shortlist rows.
- Every row leads with a short case and three facts, not the dossier.
- Each candidate's dossier is reachable in one click from the fixed left menu and returns to the shortlist with state intact.
- Comparison of two or more candidates works in both Snapshot and Full record depths.
- Fixed top bar and left menu persist on scroll; mobile drawer opens, closes, traps focus, and restores focus.
- Annotation links appear on the shortlist mandate and dossier sections while every note drawer is hidden by default.
- Clicking a note link opens exactly one right-side drawer beside its section; another link replaces the open note, and the close button, Escape, active-link toggle, and route change close it.
- A note taller than its content pads the left content to match its height on desktop; below 1240px the note stacks beneath the section with no synthetic padding.
- Computed font-size minimum is 14px and no text uses uppercase transforms at 1440px or 390px.
- Working-sheet density holds across breakpoints (no overflow); sections, lists, and candidate rows show no decorative numbering, while "Candidate N of 4" route context remains.
- Keyboard navigation, focus handling, persistence, reduced-motion behaviour, and 390 px / desktop layouts are verified in a headless browser.
- The concept investigation above states the options, evidence, and chosen approach.

## Open items

- Real engagement would replace mock copy and confirm whether compensation is shown at the summary level (currently dossier only).
- Interview probes are proposed as a starting point for the search partner to edit per committee.
- A printable PDF export was left out; browser print styles can be added if the client wants a leave-behind.
