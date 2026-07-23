# Agent Guidance

Use the BA skill and convention set in this `BA_skills` repository as the default working framework for BA-related requests.

## Routing

- Use `ba-professional` for high-level BA orchestration and artifact selection.
- Use `features-spec` with `convention set-1/foso-feature-spec-conventions.md` for Feature-level specification work.
- Use `user-story-acceptance-criteria` with `convention set-1/foso-epic-feature-story-conventions.md` and `convention set-1/foso-ac-writing.md` for Story and AC work.
- Use `diagram-wireframe` with `convention set-1/foso-wireframe-conventions.md` for wireframe work.
- Use `business-audit` when the task is to compare outputs against approved business documents and find logic gaps.

## Mandatory approval-first rule

Before making any content change, the agent must present a short plan and wait for user approval.

That plan must state:

- which skill(s) will be used
- which convention file(s) or source document(s) will be used
- which file(s) will be edited
- what will be changed
- how the change will be implemented
- why the change is needed

The agent must not create, edit, rename, move, or delete files until the user explicitly approves the plan.

## Working rule

- If the request is ambiguous, ask for clarification before editing.
- If a source, convention, or scope conflicts with another approved source, surface the conflict first.
- When proposing changes, prefer the smallest safe edit set that satisfies the request.
