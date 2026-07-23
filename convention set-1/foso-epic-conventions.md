# Epic — working convention

How to define, decompose, name, and review Epics. **Applies to every project** that uses backlog analysis and Epic-level decomposition; a project may override specific paths or naming rules in its active BA convention.

## Definition

This convention defines the working rules for:

- separating `Epic -> User Story -> Feature`
- keeping Epic scope focused on business capability rather than planning noise
- keeping Epic wording clear, source-grounded, and implementation-relevant

This convention does **not** define ERD rules, Story-detail structure, or AC writing rules.

## Scope

This convention applies to:

- business backlog analysis
- Epic decomposition into User Stories
- Epic-level scope review
- Epic wording normalization

## Core principles

1. The backlog should contain business capability content only. Do not mix in milestone planning, UAT, release readiness, hypercare, or delivery-plan tracking.
2. An Epic should represent one meaningful business domain, capability family, or operational objective.
3. An Epic must be broad enough to group related Stories, but not so broad that it becomes a vague program bucket.
4. Epic wording must describe business capability, not technical implementation.
5. Every Epic should stay traceable to a business source.

## Decomposition convention

### Epic -> User Story

When splitting User Stories under an Epic, prefer business action groups such as:

- view list
- view detail
- create
- edit
- delete
- assign or link
- monitor or look up

Rules:

- `view list` and `view detail` should normally remain separate Stories
- `view detail` and `edit` may stay together only when they belong to the same business screen and the same operating context
- a delete Story should keep true delete semantics; do not use delete wording for archive, deactivate, unpublish, or stop-using behavior

## Epic wording convention

Epic names should:

- describe one coherent business capability area
- be understandable without opening detailed specs
- avoid UI micro-detail
- avoid implementation wording

Good Epic names are business-facing and stable enough to survive downstream design changes.

## Overlap review convention

When two Epics look similar, check in this order:

1. Are they actually two parts of the same business capability family?
2. Is one Epic absorbing scope that should belong to another domain?
3. Is one Epic really a Story cluster rather than a true Epic?

Do not keep overlapping Epics just because their delivery owners differ.

## Expected outcome

An Epic set follows this convention when:

1. Each Epic clearly communicates one business capability family.
2. Epic scope is broad enough to group related Stories but still bounded.
3. Stories under the Epic can be derived without guessing the business domain.
4. The backlog does not mix business capability with planning or release-management noise.

## Anti-patterns

- Mixing Epic scope with milestone or release-planning content
- Using Epics as vague placeholders with no business boundary
- Naming Epics with UI fragments or implementation tasks
- Splitting one business domain into multiple overlapping Epics without need
- Using one Epic to hide several unrelated domains

## Cross-references

- [foso-story-ac-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-story-ac-conventions.md) — Story structure and AC writing rules
- [foso-feature-spec-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-feature-spec-conventions.md) — convention for writing Feature specification files
- [agile.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/agile.md) — skill for Epic, Feature, Story, and AC definition
