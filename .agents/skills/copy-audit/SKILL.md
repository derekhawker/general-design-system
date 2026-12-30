---
name: copy-audit
description: Review client-facing copy for filler, meta-instructions, hedging, repeated labels, and marketing tone; cut until every line carries a fact or decision cue. Use before shipping or whenever copy feels like filler.
---

# Copy Audit: Cut Filler, Meta-Copy, and Performed Sophistication

Review every visible string in the artifact as design material. Useless copy is not harmless — it insults the reader's attention and makes the design feel generated. **The best copy pass is mostly deletion.**

Shared examples of copy slop — meta-copy, filler, boilerplate labels, rhetorical symmetry, repeated disclaimers — live in [SLOP-EXAMPLES.md](../../../SLOP-EXAMPLES.md). Sequence, action-label, title/description, and help-copy guidelines live in [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); apply them while writing and verify them here.

## Phase 1: Inventory visible strings

Read the artifact end to end and group the copy: titles and headings, labels, summaries, body copy, helper/empty-state copy, footers and disclaimers, buttons and links. Ignore source comments and planning notes.

## Phase 2: Run the deletion tests

For every string, test it against these failure modes:

1. **Meta-copy.** UI instructions ("Choose a lens to see how each candidate reads…"), design rationales, defensive notes ("annotated, never hidden or ranked"), and explanations of what the page does. Remove them; put rationale in comments or a separate note.
2. **Filler and boilerplate.** Sentences with no fact, number, named entity, or decision cue ("The closest match to Harborline's margin agenda" is a judgment if it names evidence; "Start with each summary; open the dossier when you want the evidence" is instruction). Replace paragraphs with a label or a short fact list.
3. **Repeated labels.** Count nested labels per block: label + heading + subheading + bullets + note. One repeated pattern is rhythm; three or four is noise. Remove labels the content already makes obvious ("Why meet", "Three highlights").
4. **Duplication across views.** If the same fact appears in summary, dossier, and comparison, keep the sharpest version and let other views reference or condense it. Repetition is not "completeness."
5. **Hedging and disclaimers.** State the caveat once, where it matters ("as stated" on candidate-supplied figures), in the smallest useful place. Do not repeat a mock disclaimer in every card and block.
6. **Rhetorical polish.** Flag slogans, balanced antithesis ("Four candidates. One decision."), em-dash cadence, and invented sophistication. Domain language beats brand voice for working documents. Use plain nouns and verbs: "Margin recovery", "Watch-outs", "Ask them".
7. **Tone mismatch.** Match the domain: a search file uses shortlist, scope, evidence, references. A pharmacy operations document uses reimbursement, mix, sites. Don't call a shortlist "a decision" or a table "an experience."
8. **Sequence and action labels.** Put explanation before the ask: don't ask for signup before saying what the product does. Rename conflicting or bloated button labels to say directly what the action does, and attach a form's lead-in copy to the paragraph above rather than leaving a detached sales line.
9. **Repeated help and chrome.** If the same help icon/text repeats on every row, or a bright note competes with the main action, consolidate it into one shared help entry and de-emphasize the note beneath the action it supports. Keep the short caveat once, not on every block.
10. **Titles vs. descriptions.** Each point or section title should state the point, not merely label the block; move the old sentence into supporting detail and de-emphasize it. Drop descriptions that only repeat the title. In a multi-line headline, one line leads; emphasize spoken stress with italics instead of bolding many phrases.

## Phase 3: Rewrite and verify

- Replace deleted copy with the smallest label or fact needed for scanning; don't just shorten filler into shorter filler.
- Check that every remaining sentence contains a fact, a number, a named source, or a genuine decision cue.
- Check that headings still make sense with their descriptions hidden; if a title only labels, rewrite it so a scanning reader gets the point.
- Re-render and read the artifact top to bottom as a first-time user; if a line only tells the reader how clever the page is, cut it.

Summarize: strings removed, strings rewritten, and any judgment calls the user should review.
