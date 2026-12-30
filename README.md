# General Design System

Design-agent system prompt, a library of 15 procedural design skills, shared UX guidelines and slop catalogue, and published design artifacts.

**Live site:** https://derekhawker.github.io/general-design-system/

**Published artifact:** [Pharmacy CFO candidate review](https://derekhawker.github.io/general-design-system/pharmacy-cfo-candidate-review/) · [Concept investigation](https://derekhawker.github.io/general-design-system/pharmacy-cfo-candidate-review/investigation.html)

## Repository map

- `system-prompt.md` — design-agent role, workflow, principles, and skill catalogue.
- `.agents/skills/` — 15 procedural skills: production, system extraction, and review.
- `SLOP-EXAMPLES.md` — shared catalogue of slop patterns and replacements.
- `UX-GUIDELINES.md` — practical UX guidelines distilled from the Refactoring UI YouTube series, with source timestamps.
- `AGENTS.md` — repository guidance for design work.
- `docs/` — GitHub Pages site: artifact hub and individual artifacts under `docs/<name>/`.

## Local preview

```sh
npm install
npm start
```

Then open http://127.0.0.1:4173/.
