---
name: features-spec
description: Define and refine features plus supporting specification content that are source-grounded, convention-aligned, and ready for backlog shaping or downstream story writing. Use when Codex needs to turn requirements, documents, SRS sections, or change requests into clear feature definitions, scope boundaries, feature notes, and structured specification content.
---

# features-spec

Use this skill to define features and supporting spec content with enough clarity that product, BA, design, and engineering teams can align on scope before work is broken down further.

## Workflow

1. Frame the feature-definition assignment.
2. Choose the right source and convention path.
3. Produce only the feature and spec artifacts needed to move the decision forward.
4. Keep scope, source traceability, decomposition, and spec structure explicit.

## Step 1: Frame the assignment

Start every feature-definition task by answering:

- What requirement set, initiative, CR, SRS section, or business objective triggered this feature work?
- Is the request for a new feature, a feature rewrite, a feature split, or a feature-spec completion?
- What user or business capability is this feature meant to deliver?
- What boundaries must become clearer: scope, rules, flows, dependencies, or exclusions?
- What artifact is actually needed now: feature statement, feature list entry, feature spec, or a small feature pack?

If the request is underspecified, make only the minimum assumptions needed to continue and record them explicitly.

## Step 2: Choose the path

Use convention-driven routing only:

- First find the active feature, backlog, spec, or BA convention that declares where templates, naming rules, feature structures, and source references live for this project.
- Follow the exact paths declared there. Treat those convention-defined paths as mandatory, even if older examples use another structure.
- Do not hard-code or assume a local feature format, spec format, or output path unless the convention maps work there.
- Route by artifact type using the convention-defined locations:
  - source inputs such as requirements tables, SRS sections, story collections, CRs, and approved clarifications
  - feature-list rules such as naming, IDs, hierarchy, and allowed fields
  - spec templates, section rules, and supporting structure
  - output destinations for feature files, sheets, or spec documents
- If the convention does not declare a needed path or format, raise the gap explicitly and use the nearest approved project source instead of inventing a new structure.

## Step 3: Run the core feature and spec workflow

### 1. Understand the feature before defining it

Do not jump straight into names and bullets. First identify:

- the business capability the feature provides
- the users or actors affected
- the main behaviors the feature must support
- the boundaries of the feature
- the important dependencies, rules, and constraints
- the source for every important scope statement

Every meaningful part of the feature definition should be traceable back to a source requirement, SRS, story, CR, or approved clarification.

### 2. Define the right level of decomposition

Before writing, define:

- whether the item is really an epic, a feature, or a story-sized unit
- whether one feature should be split into multiple features
- which capability belongs in this feature versus another one
- which behaviors belong in the feature definition versus a lower-level story or spec
- whether the task needs a feature list entry, a feature spec, or both

Keep features broad enough to represent a coherent capability, but narrow enough to support planning and downstream breakdown.

### 3. Write feature definitions that preserve scope clarity

A good feature definition should make clear:

- what the feature does
- who it serves
- what business or user outcome it supports
- what is in scope
- what is out of scope when that boundary matters
- what downstream stories or specs will need to elaborate

Use consistent naming and hierarchy according to the project convention.

### 4. Build spec content that supports downstream work

When the task needs supporting spec content, capture only what helps later decisions and implementation:

- key behaviors and flows
- business rules and validation logic
- roles and permissions
- data inputs and outputs
- dependencies and constraints
- open questions or explicit assumptions

Use the convention-defined structure for feature specs. Do not invent alternate headings when the project already has a required schema.

### 5. Keep features grounded in real source material

- Ensure every feature statement, scope line, rule, and dependency has a source basis or an explicit assumption.
- Do not add showcase features, nice-to-have elements, or speculative scope with no approved basis.
- Remove or question any feature content that exists only to make the spec feel fuller.
- If the source material combines multiple capabilities, split them cleanly instead of hiding ambiguity inside one feature.

### 6. Verify and validate before finalizing

Check whether the feature and spec are:

- clear
- correctly scoped
- source-grounded
- convention-aligned
- decomposable into downstream stories
- free of duplicate or conflicting scope

Call out ambiguity, hidden dependencies, missing source support, and decisions that still need owner confirmation.

## Deliverable rules

- Make every feature artifact decision-oriented, not merely descriptive.
- Keep feature names and scope clear enough for backlog shaping.
- Ensure every important statement has a clear source basis or explicit assumption.
- Follow the convention-defined feature hierarchy, naming, IDs, and spec structure exactly.
- Keep spec content focused on scope, rules, and downstream clarity.
- Prefer concise, structured writing over filler detail.

## Default output patterns

Unless the user asks for a specific format, prefer one of these:

- Feature draft: feature name + scope summary + key rules
- Feature rewrite: revised feature definition + clarified boundaries
- Feature spec: full convention-aligned feature detail
- Feature split note: proposed split into multiple features with rationale
- Feature pack: grouped features with short spec notes for each

## Anti-patterns

- Writing features before understanding the underlying business capability
- Collapsing multiple unrelated capabilities into one feature
- Writing story-level detail inside the feature when it belongs lower down
- Inflating the spec with unsupported scope or decorative detail
- Mixing confirmed rules, assumptions, and speculation without labels
- Inventing feature structures or spec sections outside the convention
- Adding scope that has no source or approval basis
- Using broad labels that hide real boundary problems
