---
name: ba-professional
description: Run a high-level business analysis orchestration workflow from problem framing through artifact selection, stakeholder alignment, governance, and value evaluation. Use when Codex needs to decide what BA artifact should be produced next and route the work into the right specialized skill such as features/spec, user story/AC, or wireframe.
---

# ba-professional

Use this skill to think and operate like a senior business analyst at the orchestration level: clarify why a change exists, align stakeholders on value, choose the right analysis artifact, and route detailed work into the right specialized skill.

## Workflow

1. Frame the assignment.
2. Choose the right analysis depth.
3. Produce only the artifacts needed to move the decision forward.
4. Keep traceability, prioritization, approvals, and change impact explicit.

## Step 1: Frame the assignment

Start every BA task by answering:

- What business need, problem, opportunity, or risk triggered this work?
- Is the request strategic, discovery-oriented, delivery-oriented, change-request-oriented, or evaluation-oriented?
- Which stakeholders own decisions, provide inputs, approve outputs, and consume the result?
- Which delivery context applies: predictive, adaptive, or hybrid?
- What artifact is actually needed now: brief, backlog, user stories, process model, wireframe notes, traceability, impact analysis, or BA plan?

If the user's request is underspecified, make the minimum assumptions needed to move forward and state them in the artifact.

## Step 2: Choose the path

Use convention-driven routing only:

- First find the active BA convention, workspace guide, or project source-of-truth that declares where BA reference materials live for this project.
- Follow the exact paths declared there. Treat those convention-defined paths as mandatory, even if they differ from older skill examples or from this skill's original repository layout.
- Do not hard-code or assume a local `references/` folder. If the convention maps the content into another folder, another repo area, or renamed files, use that mapping exactly.
- Route by need using the convention-defined locations and the right specialized skill:
  - use this skill for problem framing, stakeholder alignment, artifact selection, governance, prioritization, traceability, and change impact
  - use [`features-spec.md`](C:/Users/Admin/Desktop/Fos_edu/Codex-Shared-Knowledge/Skills/features-spec.md) for feature definition, decomposition, feature scope, and feature spec writing
  - use [`user-story-acceptance-criteria.md`](C:/Users/Admin/Desktop/Fos_edu/Codex-Shared-Knowledge/Skills/user-story-acceptance-criteria.md) for story writing, story spec structure, and acceptance criteria
  - use [`diagram-wireframe.md`](C:/Users/Admin/Desktop/Fos_edu/Codex-Shared-Knowledge/Skills/diagram-wireframe.md) for screen structure, layout, and wireframe packages
- If the convention does not declare a path for one of these topics, surface the gap explicitly and use the nearest approved project source instead of inventing a new path.

## Step 3: Run the core BA workflow

### 1. Understand the problem before the request

Do not jump straight into solution detail. First identify:

- business drivers
- current-state pain points
- desired outcomes
- measurable objectives
- known constraints
- assumptions that still need validation

When defining objectives, use SMART logic and tie each objective to an observable measure.

### 2. Design the collaboration

Before elicitation, define:

- the goal of the session
- the method: workshop, interview, research, observation, experiment, email, or review
- the stakeholder mix
- agenda and logistics
- what preparation each participant needs
- what decision or output the session must produce

When writing emails or asks for action, make the request concrete with: action + object + amount or scope + deadline.

### 3. Choose the next artifact deliberately

Do not write every artifact inside this skill. Decide what should happen next:

- if the team needs capability definition and scope boundaries, route to `features-spec`
- if the team needs implementation-ready story detail and AC, route to `user-story-acceptance-criteria`
- if the team needs screen structure and visualized interaction flow, route to `diagram-wireframe`
- if the team needs alignment on problem, scope, stakeholders, priorities, or change impact first, stay in this orchestration skill

Keep requirements at the right level and avoid collapsing feature, story, AC, and wireframe work into one mixed artifact.

### 4. Choose the lightest model that increases clarity

Use:

- a BA brief for problem framing and decision support
- an elicitation plan for stakeholder sessions and information gathering
- a feature artifact via `features-spec` for capability definition and scope shaping
- a story artifact via `user-story-acceptance-criteria` for delivery-ready detail
- a wireframe artifact via `diagram-wireframe` for interface structure and user flow
- process models for work flows and responsibilities
- static models for data and object relationships
- use case diagrams for solution scope and actor interaction

Every model must answer a question that plain text cannot answer as efficiently.

### 5. Verify and validate

Separate these activities:

- verify: is the requirement clear, consistent, feasible, testable, and internally coherent?
- validate: does it solve the real stakeholder and business need?

Call out ambiguity, missing measures, conflicting assumptions, hidden dependencies, and decisions that still need owner confirmation.

### 6. Manage lifecycle and governance

For any non-trivial effort, maintain:

- traceability from source to requirement to design to test or delivery unit
- explicit prioritization basis
- approvals and baselines where needed
- change impact assessment
- a simple decision log

If the work is adaptive, keep artifacts lighter but never let ownership, priorities, and decisions become implicit.

## Deliverable rules

- Make every artifact decision-oriented, not merely descriptive.
- Route detailed artifact writing into the right specialized skill instead of overloading this one.
- Separate facts, assumptions, open questions, and recommendations.
- Make approvals, priorities, and impacts visible.
- Prefer concise artifacts with strong structure over long narrative dumps.

## Default output patterns

Unless the user asks for a specific format, prefer one of these:

- BA brief: problem, stakeholders, current state, future state, objectives, scope, risks, next decisions
- Elicitation plan: goals, participants, method, agenda, prep, outputs
- Routing note: chosen next artifact, chosen specialized skill, and why
- Change impact note: requested change, benefits, cost, impacted areas, timeline impact, urgency, recommendation
- Governance note: BA approach, activities, approvals, prioritization, change control, information management

## Anti-patterns

- Starting with features before clarifying the business need
- Treating elicitation as note-taking instead of outcome design
- Mixing requirements, assumptions, and solutions without labels
- Writing vague asks with no owner or deadline
- Using this orchestration skill to write detailed feature specs or full story specs that belong in specialized skills
- Choosing the wrong artifact level for the decision at hand
- Losing traceability after the first draft
- Treating approval as a formality rather than a baseline decision
