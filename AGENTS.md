# Agent Guidance

Use the BA skill and convention set in this `BA_skills` repository as the default working framework for BA-related requests.

## Routing

- Use `ba-professional` when the request needs high-level BA orchestration, artifact selection, scope framing, stakeholder alignment, or deciding what should be produced next.
- Use `agile` only when the request is specifically about Epic, Feature, Story, or Acceptance Criteria work. Load only the convention files that are relevant to the requested artifact level:
  - `convention set-1/foso-epic-conventions.md` for Epic work
  - `convention set-1/foso-feature-spec-conventions.md` for Feature spec work
  - `convention set-1/foso-story-ac-conventions.md` for Story and AC work
- Use `ba-professional` with `convention set-1/foso-planning-conventions.md` when the request involves backlog planning tables, priority assignment, dependency sequencing, Sprint or release placement, readiness, or capacity-aware delivery recommendations.
- Use `diagram-wireframe` with `convention set-1/foso-wireframe-conventions.md` only when the request is about wireframes, screen flows, or layout-level interaction structure.
- Use `business-audit` only when the task is to compare outputs against approved business documents, detect gaps, or check logical alignment across artifacts.
- Do not load or apply every BA skill or every convention by default. Select the smallest relevant skill and convention set that fully supports the user's actual request.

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
- Choose skills and conventions based on the user's actual need, artifact type, and decision context. Do not apply unrelated skills or conventions just because they are available in the repository.
- Do not copy the user's prompt wording directly into the final artifact by default. Use the prompt as intent input, then expand, refine, and deepen the content into clearer business-facing output with stronger structure and more complete detail.
- Only preserve the user's wording verbatim when the user explicitly confirms that the output must follow the original wording exactly.
- Ensure every output artifact uses correct encoding end to end. Do not leave broken characters, mojibake, missing diacritics, or any text corruption caused by encoding mismatches.
- Before finalizing an output file, verify that the content is preserved in the correct encoding for that artifact, with UTF-8 preferred unless the active project convention or file format requires another encoding.
- After completing any approved change, always end the final response with a concise change summary that states:
  - which files or artifacts changed
  - what was added, updated, or removed
  - which validation or verification checks were completed
  - any remaining follow-up, limitation, or user confirmation, when applicable
