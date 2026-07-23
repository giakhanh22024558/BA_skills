# Agent Guidance

Use the BA skill and convention set in this `BA_skills` repository as the default working framework for BA-related requests.

## Routing

- Use `ba-professional` for high-level BA orchestration and artifact selection.
- Use `agile` with `convention set-1/foso-epic-conventions.md`, `convention set-1/foso-feature-spec-conventions.md`, and `convention set-1/foso-story-ac-conventions.md` for Epic, Feature, Story, and AC work.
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
- Do not copy the user's prompt wording directly into the final artifact by default. Use the prompt as intent input, then expand, refine, and deepen the content into clearer business-facing output with stronger structure and more complete detail.
- Only preserve the user's wording verbatim when the user explicitly confirms that the output must follow the original wording exactly.
- Ensure every output artifact uses correct encoding end to end. Do not leave broken characters, mojibake, missing diacritics, or any text corruption caused by encoding mismatches.
- Before finalizing an output file, verify that the content is preserved in the correct encoding for that artifact, with UTF-8 preferred unless the active project convention or file format requires another encoding.
