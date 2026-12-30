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

**Decision: presenter-led hybrid, built as one self-contained HTML experience.** The shortlist overview is deliberately presentation-safe (four summary cards, one screen on a laptop). A dossier opens in place without losing the shortlist. Comparison is opt-in and layered so the presenter can show either a half-minute snapshot or a full evidence matrix. The same file works unattended before or after the meeting.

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

Working shortlist sheet: reference artifacts are a retained-search binder, a pharmacy label, and a finance working paper. Cool pale grey ground, ink, one cobalt accent, amber only for watch-outs; Archivo display/body with IBM Plex Mono for data and labels; square edges, rule-separated rows and tables instead of cards. No stock headshots, monograms, serif editorial voice, or marketing hero. The visual system is documented at the top of the HTML source.

Revisions after the first build: removed the cream/serif/copper editorial theme, hero slogan, monogram cards, mandate lens, and compare tray; replaced them with the shortlist sheet, dossier rail, exposure grid, and side-by-side matrix. Added a `copy-audit` skill and tightened the system prompt/skills against the same failure modes.

## Evaluation gate

The ticket's acceptance checks are observable:

- Four mock candidates appear on the shortlist overview.
- Every card leads with a short summary (recommendation + three highlights), not the dossier.
- Each candidate's dossier is reachable in one click and returns to the shortlist with state intact.
- Comparison of two or more candidates works in both summary and full-dossier depths.
- Keyboard navigation, focus handling, persistence, reduced-motion behaviour, and 390 px / desktop layouts are verified in a headless browser.
- The concept investigation above states the options, evidence, and chosen approach.

## Open items

- Real engagement would replace mock copy and confirm whether compensation is shown at the summary level (currently dossier only).
- Interview probes are proposed as a starting point for the search partner to edit per committee.
- A printable PDF export was left out; browser print styles can be added if the client wants a leave-behind.
