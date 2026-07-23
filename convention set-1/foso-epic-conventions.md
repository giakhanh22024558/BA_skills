# Epic - working convention

How to define, decompose, name, and review Epics. **Applies to every project** that uses backlog analysis and Epic-level decomposition; a project may override specific paths or naming rules in its active BA convention.

## Definition

This convention defines the working rules for:

- separating `Epic -> Feature -> Story -> AC`
- keeping Epic scope focused on business capability rather than planning noise
- keeping Epic wording clear, source-grounded, and implementation-relevant

This convention does **not** define Feature-spec structure, Story-detail structure, or AC writing rules.

## Scope

This convention applies to:

- business backlog analysis
- Epic decomposition into Features
- Epic-level scope review
- Epic wording normalization

## Core principles

1. The backlog should contain business capability content only. Do not mix in milestone planning, UAT, release readiness, hypercare, or delivery-plan tracking.
2. An Epic should represent one meaningful business domain, capability family, or operational objective.
3. An Epic must be broad enough to group related Features, but not so broad that it becomes a vague program bucket.
4. Epic wording must describe business capability, not technical implementation.
5. Every Epic should stay traceable to a business source.
6. Stories should not be derived directly from an Epic by default. They should normally be derived later from approved Feature scope and Feature flow.

## Decomposition convention

### Epic -> Feature

When splitting Features under an Epic, prefer coherent capability slices such as:

- list management
- detail management
- creation flow
- editing flow
- assignment or linking flow
- approval or review flow
- monitoring or lookup flow

Each Feature under an Epic should:

- represent one meaningful capability slice inside the Epic boundary
- stay business-facing rather than implementation-facing
- be narrow enough to support its own spec, rules, and flow
- remain broad enough to contain one or more Story slices when needed

Avoid:

- using one Feature to hide multiple unrelated sub-domains
- creating Features that are so small they collapse into field-level UI fragments
- deriving Stories directly from the Epic before Feature boundaries are defined

### Feature before Story

Use the Epic to define the large business viewpoint first.

Then:

1. define the Features that sit inside that Epic
2. write Feature specs for the Features that need deeper scope and behavior definition
3. derive Stories from Feature flow using vertical slicing

This sequence helps keep scope boundaries stable and prevents Story-writing from drifting into ungrouped screen fragments.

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
3. Is one Epic really just a Feature cluster rather than a true Epic?

Do not keep overlapping Epics just because their delivery owners differ.

## Expected outcome

An Epic set follows this convention when:

1. Each Epic clearly communicates one business capability family.
2. Epic scope is broad enough to group related Features but still bounded.
3. Features under the Epic can be derived without guessing the business domain.
4. Stories can later be derived from Features without skipping the Feature layer.
5. The backlog does not mix business capability with planning or release-management noise.

## Anti-patterns

- Mixing Epic scope with milestone or release-planning content
- Using Epics as vague placeholders with no business boundary
- Naming Epics with UI fragments or implementation tasks
- Splitting one business domain into multiple overlapping Epics without need
- Using one Epic to hide several unrelated domains
- Treating an Epic like a direct Story container without defining Features first

## Cross-references

- [foso-feature-spec-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-feature-spec-conventions.md) - convention for writing Feature specification files
- [foso-story-ac-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-story-ac-conventions.md) - Story structure and AC writing rules
- [agile.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/agile.md) - skill for Epic, Feature, Story, and AC definition
