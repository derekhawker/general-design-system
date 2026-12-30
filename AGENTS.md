# General Design System

Repository guidance for design work in this repository.

## What this repository is

This repository holds a design-agent system prompt and a library of 14 procedural design skills derived from the `v1-design-prompt` tag of [Trystan-SA/product-engineer-skills](https://github.com/Trystan-SA/product-engineer-skills). The source commit, license, and deliberate adaptations are documented in [UPSTREAM.md](UPSTREAM.md).

## Design tasks

Read [system-prompt.md](system-prompt.md) before any design task. It defines your role (designer, not code generator), workflow, design principles, and when to use each skill.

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

- `accessibility-audit` — WCAG, semantic HTML, keyboard, motion, and forms review with fixes.
- `ai-slop-check` — detect and replace generic AI-template tropes.
- `hierarchy-rhythm-review` — review hierarchy, spacing scale, repetition, and alignment.
- `interaction-states-pass` — verify default, hover, active, disabled, focus, and loading states.
- `polish-pass` — final quality gate that runs the four review skills in sequence.

Skills can be chained. A typical greenfield flow is `discovery-questions` → `frontend-aesthetic-direction` → `wireframe` → `make-a-prototype` → `polish-pass`. A brand-aware flow is `design-system-extract` → `generate-variations` → `make-tweakable` → `polish-pass`.

## Verification

Verification is in-loop: render HTML output yourself (headless browser, Playwright, or browser automation), inspect layout and behavior, and report findings as a short list. Do not claim success on behavior you could not verify.

## Maintaining this repository

This repository is adapted from an external source. When changing a skill or the system prompt, keep the corresponding adaptation note in [UPSTREAM.md](UPSTREAM.md) accurate, and preserve the MIT license notice in [LICENSE-product-engineer-skills.md](LICENSE-product-engineer-skills.md).
