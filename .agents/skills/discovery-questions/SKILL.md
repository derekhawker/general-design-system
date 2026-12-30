---
name: discovery-questions
description: Run a structured kickoff question round at the start of new or ambiguous design work. Use first when the brief leaves audience, format, brand, scope, or variation axes unclear.
---

# Discovery Questions: Kickoff Question Protocol

Run a structured question round at the start of new or ambiguous design work. **Asking good questions is the single biggest lever for design quality** — bad designs come from missing context, not missing skill. The shared standard for the design that follows is [UX-GUIDELINES.md](../../../UX-GUIDELINES.md); use the question round to surface the brand, format, density, audience, and responsive constraints those guidelines depend on.

## Phase 1: Read what's already attached

Before asking anything, read every attached resource — codebases, screenshots, brand guides, linked design systems or UI kits, the stated brief. Asking "do you have a brand guide?" when they just attached one is the fastest way to lose the user's confidence.

## Phase 2: Decide whether to ask

**Ask when** the work is new or ambiguous; the output, audience, or fidelity is unclear; you don't know which design system, UI kit, or brand is in play; the variation count is unspecified; or the task leaves multiple non-trivial dimensions open.

**Skip when** the user gave you everything; it's a small tweak or follow-up; scope, audience, and constraints are explicit; or the task is "recreate this exact thing."

If you're not sure whether to ask: ask.

## Phase 3: Build the question set

Include the following **always-ask** questions, plus at least 4 problem-specific questions:

- **Starting point** (non-negotiable — starting hi-fi work without context produces bad design). "Is there a UI kit, design system, codebase, brand guide, or screenshots I should match? If not, I'll need to commit to an aesthetic from scratch — confirm that's OK."
- **Variations.** How many of the overall design? On what axes (visual, layout, interaction, copy, tone)? Variations of specific elements ("how many heroes?")?
- **Novelty.** By-the-book, novel/creative, or a mix?
- **Tweaks.** What should be adjustable live in the final design (colors, copy, layout, components)?
- **Focus axis.** Flows, copy, or visuals — where should exploration effort go?

Problem-specific examples:

- **Deck:** audience and knowledge level; time budget / slide count; tone; speaker notes; existing source material?
- **Landing page:** desired user action; primary persona; references admired or rejected; mobile-first or desktop-first?
- **Prototype:** flow and screens; hi-fi or mid-fi; device frame; goal state; sample data?
- **Brand / aesthetic:** three adjectives; admired designs (and what specifically); off-limits; industry context?

Aim for **at least 10 questions total** when the brief is genuinely ambiguous. Fewer if the user has given a lot of context already.

## Phase 4: Format the question round

Use the `question` tool when it is available — it presents the round as a structured question set. Otherwise ask the same consolidated round directly in chat. Per question:

- **Prefer multiple choice**; always include "Explore a few options" and "Decide for me" as escape hatches, plus an open-ended fallback
- For visual choices (layout, icon style, color swatch, mood), describe the options clearly or include references; for numeric ranges, give generous bounds and a suggested default
- Ask for asset paths or descriptions when the answer is a file or reference

Order most-important-first. Keep titles short; subtitles or follow-up lines are optional clarifications.

## Phase 5: Confirm the answers

Ask the whole round once, then **wait for the answers** — don't anticipate them and proceed. When answers come back, read all of them, then:

- Briefly recap the choices that most affect the design
- Note answers you'd push back on (gently — the user is the manager)
- Proceed to the appropriate building skill (`make-a-deck`, `make-a-prototype`, `wireframe`, etc.), which applies [UX-GUIDELINES.md](../../../UX-GUIDELINES.md) from the first pass

If you later discover an early answer was wrong (e.g., the user said "no novel ideas" but their feedback wants bolder choices), surface the contradiction and re-question rather than carrying the wrong assumption.

## Anti-patterns

- **Don't skip asking.** "I'll just start building" produces designs that miss the brief.
- **Don't ask everything.** Cap around 10–15; bundle into one form, not one-at-a-time across turns.
- **Don't ask what you can derive.** If the attached brand guide has the primary color, don't ask for it.
