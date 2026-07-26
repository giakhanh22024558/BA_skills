---
name: agile
description: Run an Agile backlog-definition workflow from Epic framing through Feature scoping, Story slicing, and Acceptance Criteria writing. Use when Codex needs to turn requirements, change requests, specs, or business clarifications into source-grounded Epic, Feature, Story, and AC artifacts that follow project conventions and stay ready for design, engineering, QA, and audit work.
---

# agile

Use this skill to shape backlog artifacts across the full Agile analysis chain: understand the business intent, place the request at the right level, define Features under the right Epic, slice Stories from Feature behavior, and write Acceptance Criteria that confirm outcomes without drifting into UI narration.

## Workflow

1. Frame the backlog-definition assignment.
2. Choose the active convention path.
3. Decide the right artifact level.
4. Define or refine Epic, Feature, Story, and AC content with strict source traceability.
5. Validate scope, logic, and delivery readiness before finalizing.

## Step 1: Frame the assignment

Start every Agile analysis task by answering:

- What requirement set, CR, initiative, approved clarification, or business objective triggered this work?
- Is the request about Epic framing, Feature definition, Story slicing, AC writing, or a combination of these?
- Which actor, business capability, or operational outcome is the real center of the request?
- What ambiguity must be reduced now: scope, flow, rule, behavior, dependency, or acceptance boundary?
- What artifact is actually needed now: Epic note, Feature spec, Story detail, AC pack, or a small backlog slice?

If the request is underspecified, make only the minimum assumptions needed to continue and label them explicitly.

## Step 2: Choose the path

Use convention-driven routing only:

- First find the active BA convention, backlog convention, or project guide that declares where templates, naming rules, section rules, and output paths live.
- Follow the exact paths declared there. Treat those convention-defined paths as mandatory, even if older examples use another structure.
- Do not hard-code or assume local templates, filenames, or output destinations unless the convention maps work there.
- Route by artifact type using the convention-defined locations:
  - Epic rules and decomposition logic
  - Feature spec structure and section rules
  - Story detail structure and AC writing rules
  - planning rules for priority, dependency sequencing, readiness, and Sprint or release placement
  - source inputs such as requirement docs, SRS sections, change requests, existing backlog items, approved wireframes, and confirmed clarifications
- When backlog items must be prioritized or scheduled, load the active planning convention. For FosEdu, use `convention set-1/foso-planning-conventions.md`. Keep planning metadata separate from canonical business scope.
- If the convention does not declare a needed path or format, surface the gap explicitly and use the nearest approved project source instead of inventing a structure.

## Step 3: Decide the right artifact level

Before writing, decide whether the request belongs at Epic, Feature, Story, or AC level.

### Epic

Use Epic level when the team needs one broad business capability area, operational objective, or domain-level scope bucket.

Epic mindset:

- keep the Epic broad enough to contain multiple Features
- describe business capability, not implementation
- use the Epic as the large-angle viewpoint that groups related Features coherently
- do not let one Epic absorb unrelated business domains

### Feature

Use Feature level when the team needs one coherent capability slice under an Epic.

Feature mindset:

- write Features under an Epic, not floating independently
- treat the Epic as the broader business viewpoint and the Feature as a more concrete capability slice inside that scope
- keep one Feature focused enough to be specified clearly, but broad enough to contain multiple Story slices when needed
- use Feature specs to explain scope, end-to-end flow, wireframe references, component meaning, business rules, and system behavior

### Story

Use Story level when the team needs a user-centered delivery slice that can be built and tested end-to-end.

Story mindset:

- slice Stories vertically from Feature behavior, not mechanically from screens or UI blocks
- each Story should deliver one complete, testable user-visible behavior
- a Story should be small enough to finish within one Sprint
- prefer user value and coherent behavior over layout-based splitting

### Acceptance Criteria

Use AC level when the team needs to confirm how a Story is accepted.

AC mindset:

- use AC to confirm outcomes, not to rewrite the full UI
- make every AC observable and testable
- use AC to answer "how do we know this Story is done correctly?"
- do not use AC as a substitute for Business Rules

## Step 4: Run the core Agile workflow

### 1. Understand the business intent before naming artifacts

Do not jump straight into titles and templates. First identify:

- the business objective
- the actor or stakeholder affected
- the trigger or initiating condition
- the end-to-end behavior that matters
- the business constraints and dependencies
- the source for every important scope statement

Every meaningful Epic, Feature, Story, rule, and AC should stay traceable to an approved source.

### 2. Define boundaries before decomposition

Before splitting anything, define:

- what belongs in this Epic versus another Epic
- what belongs in this Feature versus another Feature
- what must become a Story versus remain Feature-level context
- which details belong in Business Rules, System Behavior, Story flow, or AC
- what is clearly out of scope

Do not let decomposition become a disguised form of scope expansion.

### 3. Define Features under the right Epic

When a request needs Feature work:

- first identify the Epic that owns the broader business capability
- then define the Feature as one coherent slice inside that Epic
- keep the Feature name business-facing and stable enough to survive downstream design changes
- ensure the Feature spec stays grounded in objective, users, triggers, expected outcome, and scope

Do not place Features under Stories. Stories should be derived later from Feature behavior and flow.

### 4. Slice Stories from Feature flow using vertical slicing

When a Feature is broad enough to require Stories:

- break the Feature flow into smaller user-centered behavior slices
- ensure each Story still includes user intent, business condition, system response, and verifiable outcome
- write each Story in the standard User Story pattern: `As an <actor>, I want <action or capability>, so that <outcome or value>`
- avoid splitting by screen shell, form shell, popup shell, or success page unless the business value truly separates that way

Good Stories are complete enough to review, build, and test as one coherent behavior.

### 5. Write Feature and Story details at the right layer

When a Feature spec is needed, keep the document aligned to the approved convention and emphasize:

- Feature Brief
- End-to-End Flow, preferably in Mermaid
- Wireframe
- Component Description
- Business Rules
- System Behavior

When a Story detail is needed, keep the document aligned to the approved convention and emphasize:

- Description
- Preconditions
- Main Flow, using Mermaid when the behavior contains branching or notable state change
- Alternative Flow when meaningful
- Postconditions
- Wireframe and Component Description only when they materially belong
- Acceptance Criteria

Do not duplicate Feature-level material inside the Story without a clear need.

### 6. Separate Business Rules from System Behavior deliberately

When defining Feature logic:

- use Business Rules for constraints that must remain true regardless of UI or implementation
- use System Behavior for the visible or functional system response when those rules are applied
- use Mermaid flow diagrams when the logic needs clearer decision-path visualization across multiple states or branches

This separation helps BA, Designer, Developer, and QA align on the same logic without relying on inference.

### 7. Write Acceptance Criteria that confirm outcomes

Acceptance Criteria should:

- confirm what result must happen
- cover meaningful happy path, validation, exception, and state-based outcomes
- stay concise enough that QA can test each point independently
- avoid retelling the entire UI layout, field inventory, or implementation sequence

Use scenario-style AC when the Story contains branching logic or timing-sensitive behavior.

## Step 5: Verify and validate before finalizing

Check whether the backlog artifacts are:

- placed at the correct level
- source-grounded
- convention-aligned
- clearly scoped
- logically consistent across Epic, Feature, Story, and AC
- decomposable into downstream design, engineering, and QA work

Call out ambiguity, missing source support, hidden dependencies, overlap, and approval gaps explicitly.

When the request includes planning, also verify that:

- every planned row maps to a canonical backlog ID
- priority has evidence and a decision owner
- dependencies and readiness are explicit
- sequence follows the critical path and a coherent end-to-end business journey
- blocked, inactive, or deprecated items are not silently committed to a Sprint
- estimates and capacity assumptions come from the responsible delivery team

## Deliverable rules

- Make every artifact decision-oriented, not merely descriptive.
- Keep Epic, Feature, Story, and AC at their proper levels.
- Follow the active convention for paths, naming, structure, and language.
- Separate confirmed logic, assumptions, open questions, and recommendations.
- Do not add decorative scope, filler detail, or unsupported UI content.
- Prefer concise, structured writing over template-filling for its own sake.

## Default output patterns

Unless the user asks for a specific format, prefer one of these:

- Epic note: Epic statement + capability boundary + candidate Features
- Feature draft: Feature name + Epic mapping + scope summary + key rules
- Feature spec: full convention-aligned Feature detail
- Story draft: Story statement + short description + AC set
- Story detail: full convention-aligned Story structure
- AC rewrite pack: existing Story + rewritten AC + open issues
- backlog split note: proposed Epic / Feature / Story split with rationale

## Anti-patterns

- Starting to write artifacts before understanding the business objective
- Letting one Epic mix several unrelated business domains
- Writing Features with no Epic context
- Placing Features under Stories
- Splitting Stories mechanically by screen, popup, or layout fragment
- Writing AC as a UI walkthrough instead of an outcome check
- Mixing Business Rules and System Behavior into one vague block
- Repeating Feature-level content inside Stories with no reason
- Adding scope that has no source or approval basis
- Following old file paths instead of the active convention path
