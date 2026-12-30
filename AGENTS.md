# General Design System

Repository guidance for design work in this repository.

The shared catalogue of slop patterns and replacements is [SLOP-EXAMPLES.md](SLOP-EXAMPLES.md). Review skills reference it; add new patterns there first. [UX-GUIDELINES.md](UX-GUIDELINES.md) holds practical UX guidelines distilled from the Refactoring UI YouTube series; read it before design work and apply it in production skills from the first pass. Review skills verify the same standard.

## What this repository is

This repository holds a design-agent system prompt and a library of 15 procedural design skills.

## Design tasks

Read [system-prompt.md](system-prompt.md) and [UX-GUIDELINES.md](UX-GUIDELINES.md) before any design task. They define your role (designer, not code generator), workflow, design principles, first-pass UX defaults, and when to use each skill.

Skills live in `.agents/skills/<name>/SKILL.md`. When a request matches a skill description, load the skill with the `skill` tool when available, or read the matching `SKILL.md` directly, then follow its phases. Skills are reference procedures, not blanket authorization for edits outside the requested scope.

### Production skills

- `discovery-questions` — kickoff question round for new or ambiguous work.
- `frontend-aesthetic-direction` — commit to a concrete look when no brand or design system exists.
- `wireframe` — low-fidelity exploration, three or more variations.
- `make-a-deck` — fixed-size HTML slide presentation that letterboxes to any viewport.
- `make-a-prototype` — clickable interactive prototype with real state and feedback.
- `make-tweakable` — floating Tweaks panel with live updates and persistence.
- `generate-variations` — three or more hi-fi variations across substantive axes in one file.

### System skills

- `design-system-extract` — pull design tokens from a brand, codebase, or screenshots.
- `component-extract` — inventory reusable components, variants, and states.

### Review skills

- `accessibility-audit` — WCAG, semantic HTML, keyboard, motion, forms, contrast/legibility, hit-target, and minimum-font-size review with fixes.
- `ai-slop-check` — detect and replace generic AI-template tropes, border soup, misleading semantics, and failing color roles.
- `hierarchy-rhythm-review` — review hierarchy, spacing scale, alignment, reading measure, table scanability, consistency, legibility floor, and sentence-case discipline.
- `interaction-states-pass` — verify default, hover, active, disabled, focus, and loading states.
- `copy-audit` — cut filler, meta-copy, hedging, repeated labels, and marketing tone from client-facing copy.
- `polish-pass` — final quality gate that runs the five review skills in sequence.

Skills can be chained. A typical greenfield flow is `discovery-questions` → `frontend-aesthetic-direction` → `wireframe` → `make-a-prototype` → `polish-pass`. A brand-aware flow is `design-system-extract` → `generate-variations` → `make-tweakable` → `polish-pass`.

## Artifacts and publishing

Save deliverables under `docs/` so GitHub Pages can publish them. One folder per design at `docs/<name>/index.html`, with its investigation or notes colocated at `docs/<name>/investigation.md` (YAML front matter so Pages renders it). Link designs from `docs/index.html`. Keep finished HTML out of the repository root. Preview locally with `npm start`.

## Verification

Verification is in-loop: render HTML output yourself (headless browser, Playwright, or browser automation), inspect layout and behavior, and report findings as a short list. Do not claim success on behavior you could not verify.
