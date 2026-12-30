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

- **At the summary (four compact parameters per candidate):** current scope (revenue / EBITDA / footprint), sector depth, signature value-creation pattern, and timing or location. These sit directly with the short "why meet" statement and three highlights — enough to decide who to open.
- **In the dossier (full parameter table):** add capital and governance exposure, team and systems scale, compensation as stated, and fit with Harborline's stated priorities.
- **In comparison:** the same parameters become matrix rows, so the row order matches the mental model built on the cards. All numbers supplied by candidates are labelled "as stated."

## Comparison model

Comparison is wanted, but it should not turn the first view into a spreadsheet. The design uses:

1. **Opt-in compare tray.** Each summary card has an "Add to compare" control. A persistent tray collects two to four candidates and enables the compare view. Selection survives reloads.
2. **Layered matrix.** The default comparison shows the summary and four key parameters, the top interview probe, and the main area to explore. A "Full dossier" toggle adds evidence stories, reimbursement depth, leadership and governance, motivation, logistics, and diligence notes. This combines summary comparison, parameter comparison, and dossier comparison without forcing all three at once.
3. **Honest rows.** "Areas to explore" is a first-class comparison row, not buried in a dossier appendix. The matrix is a decision aid, not a sales sheet.
4. **Mandate lens.** A three-way lens control ("Margin & turnaround", "Growth & capital", "Governance & public markets") annotates each summary with how that candidate reads against one committee priority. It changes emphasis, never hides candidates or invents a ranking.

## Presentation and aesthetic direction

Quiet executive-search editorial: warm paper, forest ink, a single copper accent, serif display with a plain sans for data and controls. No stock headshots or invented photography; candidates carry monogram plates so the experience stays clearly a mock dossier. The visual system is documented in the HTML source.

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
