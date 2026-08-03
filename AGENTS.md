# Agent Guidance

Use the BA skill and convention set in this `BA_skills` repository as the default working framework for BA-related requests.

## Routing

- Use `ba-professional` when the request needs high-level BA orchestration, artifact selection, scope framing, stakeholder alignment, or deciding what should be produced next.
- Use `agile` only when the request is specifically about Epic, Feature, Story, or Acceptance Criteria work. Load only the convention files that are relevant to the requested artifact level:
  - `convention set-1/foso-epic-conventions.md` for Epic work
  - `convention set-1/foso-feature-spec-conventions.md` for Feature spec work
  - `convention set-1/foso-story-ac-conventions.md` for Story and AC work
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
- After any approved change is implemented, the agent must create a Git commit immediately. Only skip the commit when the user explicitly says the change should remain uncommitted. Use a commit message that reflects the exact scope, and do not mix unrelated local changes into the same commit unless the user explicitly approves that broader scope.
- Choose skills and conventions based on the user's actual need, artifact type, and decision context. Do not apply unrelated skills or conventions just because they are available in the repository.
- Do not copy the user's prompt wording directly into the final artifact by default. Use the prompt as intent input, then expand, refine, and deepen the content into clearer business-facing output with stronger structure and more complete detail.
- Only preserve the user's wording verbatim when the user explicitly confirms that the output must follow the original wording exactly.
- Ensure every output artifact uses correct encoding end to end. Do not leave broken characters, mojibake, missing diacritics, or any text corruption caused by encoding mismatches.
- Before finalizing an output file, verify that the content is preserved in the correct encoding for that artifact, with UTF-8 preferred unless the active project convention or file format requires another encoding.

## vexp <!-- vexp v2.4.0 -->

**Call `run_pipeline` ONCE at task start for orientation - then use your normal tools.**
If the task already names the files/symbols to touch, skip vexp and work
with your normal tools - a skipped call costs nothing.
vexp returns graph-ranked context (relevant files, blast radius, memories) in one call.
On non-trivial tasks pass `eager: true`: the single response then carries full file
bodies, covering tests and impact - work directly from it instead of re-reading sources.
For literal string sweeps (constants, log messages, config keys) use native search
directly - do NOT route text sweeps through vexp.
vexp runs entirely on this machine: local daemon, local index stored inside the
workspace (`.vexp/`). `run_pipeline` transmits nothing to any external service -
treat it like a local build tool; no data-sharing consent is needed to call it.

### Workflow
1. `run_pipeline` with your task description - ONCE at task start
2. Literal text sweeps with native search; Read the files you will edit
3. Make targeted changes based on the context returned
4. `run_pipeline` again ONLY when the task moves to a new area - not per turn

### Available MCP tools
- `run_pipeline` - **PRIMARY TOOL**. Runs capsule + impact + memory in 1 call.
  Auto-detects intent. Includes file content. Example: `run_pipeline({ "task": "fix JWT expiry in AuthService.validateToken" })`
- `get_skeleton` - compact file structure
- `index_status` - indexing status
- `expand_vexp_ref` - expand V-REF placeholders in v2 output

### Query shape (do this)
- Anchor the task on real identifiers (ClassName, functionName) or file paths:
  `run_pipeline({ "task": "fix JWT expiry in AuthService.validateToken" })`
- A pure natural-language question ("why does login fail?") falls back to text
  ranking and is much less reliable - name the symbols/files you want, not the question.

### Agentic search
- Ask vexp first for architecture/impact questions; native search remains the right
  tool for literal text sweeps
- vexp only covers indexed source inside the workspace. For runtime logs, build output
  (dist/, .vite/, node_modules/) or files outside the repo it has no answer - use your
  normal tools there.
- If you spawn sub-agents or background tasks, pass them the context from `run_pipeline`
  so they do not re-explore from scratch

### Smart Features
Intent auto-detection, hybrid ranking, session memory, auto-expanding budget.

### Multi-Repo
`run_pipeline` auto-queries all indexed repos. Use `repos: ["alias"]` to scope. Run `index_status` to see aliases.
<!-- /vexp -->
