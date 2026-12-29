---
name: spec-driven-development
description: Use only in projects whose AGENTS.md explicitly opts into the spec-driven-development skill. Maintain concise requirements and the technical decisions that satisfy them.
---

# Spec-driven development

Start in `specs/core/`. Keep shared behavior there. Add a sibling such as `specs/offline-sync/` when a distinct capability merits independent maintenance. Name it for the subject using the project's vocabulary and lowercase hyphens. Give each requirement one home.

```text
specs/
├── core/
│   ├── requirements.md
│   └── design.md
└── offline-sync/
    └── requirements.md
```

Here, offline sync has its own requirements. Add `offline-sync/design.md` when a decision meets the criterion below.

1. Before coding, read the relevant specs and draft the change in `requirements.md`. Give each requirement its own coded heading, e.g. `## CORE-001 Offline access`, followed by a short statement of observable behavior or a hard constraint. Use a project-unique, stable ID. Preserve it when moving or editing the requirement.
2. Resolve ambiguity with the user when plausible interpretations change behavior or a consequential trade-off needs their judgment. Proceed on an already authorized implementation when the draft reflects the agreed intent.
3. Create `design.md` alongside the requirements when you considered multiple viable alternatives and the best choice was unclear. Cite the requirement ID and briefly explain which trade-off favored the chosen option.
4. Implement and verify the affected requirements against their stated outcomes. Report the checks in the PR or handoff. Update the same documents as decisions evolve. Confirm changes to agreed behavior with the user.
