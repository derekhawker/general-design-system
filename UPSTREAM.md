# Upstream source and adaptations

## Source

- Repository: <https://github.com/Trystan-SA/product-engineer-skills>
- Reference: `v1-design-prompt` tag (commit `3c3ddb07d7aa3fef051d83608596470c95cfd8fe`)
- Variant used as the base: `codex/`
- License: MIT (see [LICENSE-product-engineer-skills.md](LICENSE-product-engineer-skills.md))

The tag ships two variants of the same prompt and 14 skills: `claude/` (parallel review agents; `system-prompt.md` only) and `codex/` (single agent loop; `AGENTS.md` and `system-prompt.md`). This repository uses the `codex/` variant because it is the variant that ships an `AGENTS.md` entry point and a sequential review model that fits a general agent environment.

## Inventory

- All 14 skills from `codex/skills/*.md` are present. None were dropped.
- `codex/system-prompt.md` is present as [system-prompt.md](system-prompt.md).
- `codex/AGENTS.md` was expanded into [AGENTS.md](AGENTS.md) for this repository.
- The upstream `LICENSE` is preserved as [LICENSE-product-engineer-skills.md](LICENSE-product-engineer-skills.md).

Upstream skill file | Location here
--- | ---
`codex/skills/accessibility-audit.md` | `.agents/skills/accessibility-audit/SKILL.md`
`codex/skills/ai-slop-check.md` | `.agents/skills/ai-slop-check/SKILL.md`
`codex/skills/component-extract.md` | `.agents/skills/component-extract/SKILL.md`
`codex/skills/design-system-extract.md` | `.agents/skills/design-system-extract/SKILL.md`
`codex/skills/discovery-questions.md` | `.agents/skills/discovery-questions/SKILL.md`
`codex/skills/frontend-aesthetic-direction.md` | `.agents/skills/frontend-aesthetic-direction/SKILL.md`
`codex/skills/generate-variations.md` | `.agents/skills/generate-variations/SKILL.md`
`codex/skills/hierarchy-rhythm-review.md` | `.agents/skills/hierarchy-rhythm-review/SKILL.md`
`codex/skills/interaction-states-pass.md` | `.agents/skills/interaction-states-pass/SKILL.md`
`codex/skills/make-a-deck.md` | `.agents/skills/make-a-deck/SKILL.md`
`codex/skills/make-a-prototype.md` | `.agents/skills/make-a-prototype/SKILL.md`
`codex/skills/make-tweakable.md` | `.agents/skills/make-tweakable/SKILL.md`
`codex/skills/polish-pass.md` | `.agents/skills/polish-pass/SKILL.md`
`codex/skills/wireframe.md` | `.agents/skills/wireframe/SKILL.md`

## Deliberate departures

1. **OpenCode skill layout.** Upstream stores flat `skills/<name>.md` files. Here each skill is `.agents/skills/<name>/SKILL.md` with YAML `name` and `description` frontmatter so OpenCode discovers and loads it. Skill bodies keep the upstream headings and phases.
2. **Platform-neutral wording.** References to "Codex runs as a single agent loop" in `accessibility-audit`, `hierarchy-rhythm-review`, `polish-pass`, and `system-prompt.md` were reworded for a general single-agent environment.
3. **Question tool.** `discovery-questions` referred to a host-specific `questions_v2` form tool. It now uses the `question` tool when available, with a consolidated chat fallback, and keeps the same question set and phases.
4. **Starter components.** `make-a-deck`, `make-a-prototype`, `generate-variations`, `wireframe`, and `component-extract` referred to host starter components (`copy_starter_component`, `deck_stage.js`, device-frame JSX starters, `design_canvas.jsx`) that are not shipped in the upstream tag. Those references were replaced with self-contained HTML/CSS/JS requirements: build the deck shell, device frame, and comparison canvas directly in the output file.
5. **Tweak persistence.** `make-tweakable` assumed a host toolbar and postMessage edit-mode protocol. The skill now specifies a local show/hide toggle, `localStorage` persistence, and the `TWEAK_DEFAULTS` marker block; the original host protocol is retained as an optional path only when a host is expected.
6. **Skill loading and paths.** `system-prompt.md` chapter 20 now points at `.agents/skills/<name>/SKILL.md` and says to use the `skill` tool when available or read the file directly. Chapter 4 names the `frontend-aesthetic-direction` skill instead of the older "Frontend Design" name.
7. **AGENTS.md.** Upstream `codex/AGENTS.md` was a short pointer to `system-prompt.md`. This repository's `AGENTS.md` adds repository purpose, the skill catalogue, verification expectations, and links to this provenance file.

No design principles, review criteria, or skill triggers were intentionally changed beyond these platform adaptations.

## Upstream license

The upstream project is MIT licensed, copyright (c) 2026 Trystan Sarrade. The full notice is in [LICENSE-product-engineer-skills.md](LICENSE-product-engineer-skills.md).
