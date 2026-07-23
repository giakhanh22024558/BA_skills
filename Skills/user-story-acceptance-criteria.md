---
name: user-story-acceptance-criteria
description: Write and refine user stories plus acceptance criteria that are source-grounded, testable, decision-ready, and aligned to project conventions. Use when Codex needs to turn requirements, stories, specs, change requests, or clarifications into clean story statements, clear acceptance boundaries, and implementation-ready acceptance criteria.
---

# user-story-acceptance-criteria

Use this skill to write user stories and acceptance criteria that are clear enough for product, design, engineering, QA, and business stakeholders to make decisions and move work forward.

## Workflow

1. Frame the story-writing assignment.
2. Choose the right source and convention path.
3. Produce only the story and acceptance artifacts needed to move delivery forward.
4. Keep scope, traceability, testability, and assumptions explicit.

## Step 1: Frame the assignment

Start every story-writing task by answering:

- What requirement, feature, CR, SRS section, or clarification triggered this story work?
- Is the request for a new story, a story revision, an AC rewrite, or a story-spec completion?
- Which user, actor, or stakeholder is the story really about?
- What outcome, behavior, or rule must become clearer through this story?
- What artifact is actually needed now: story statement, AC set, story spec, or a small story pack?

If the request is underspecified, make only the minimum assumptions needed to move forward and record them explicitly.

## Step 2: Choose the path

Use convention-driven routing only:

- First find the active story, feature, backlog, or BA convention that declares where templates, writing rules, naming rules, and source references live for this project.
- Follow the exact paths declared there. Treat those convention-defined paths as mandatory, even if older examples use another structure.
- Do not hard-code or assume a local template path, story format, or AC format unless the convention maps work there.
- Route by artifact type using the convention-defined locations:
  - source inputs such as specs, features, SRS sections, change requests, and approved clarifications
  - story-detail templates and section rules
  - AC writing guidance and language rules
  - output destinations for story files or story packs
- If the convention does not declare a needed path or format, raise the gap explicitly and use the nearest approved project source instead of inventing a new structure.

## Step 3: Run the core story and AC workflow

### 1. Understand the story before writing it

Do not jump straight into a user-story sentence. First identify:

- the business purpose of the story
- the actor who benefits or acts
- the action or capability that changes
- the rule, constraint, or condition that shapes the behavior
- the observable result of success
- the source for every important rule, field, and outcome

Every meaningful part of the story should be traceable back to a source requirement, feature, spec, AC note, SRS, or approved clarification.

### 2. Define the right story scope

Before writing, define:

- whether this is one story or multiple stories
- what belongs inside this story versus another story
- what must be stated in the story sentence versus in the description
- which rules belong in AC versus in supporting spec text
- whether the story needs a wireframe reference or component description

Keep the story atomic enough to be understandable, estimable, and testable.

### 3. Write the story in the lightest format that preserves clarity

Use:

- a concise user story when the behavior is user-facing and can be expressed simply
- a structured description when business rules need more explanation
- a component description when the story must define screen-level behavior before or alongside a wireframe
- explicit AC statements when behavior boundaries, validation rules, and alternate outcomes must be testable

Do not force non-functional or system-only requirements into weak user-story phrasing if that makes the requirement less clear.

### 4. Write acceptance criteria that are testable and bounded

Acceptance criteria should:

- define success conditions clearly
- cover validation, visibility, permissions, state changes, and error handling where relevant
- use the convention-defined language and structure for the project
- stay grounded in real supported behavior rather than speculative edge cases
- be precise enough for QA and engineering to implement and verify

Every AC should answer a real acceptance question, not restate the story in another sentence.

### 5. Keep the story spec disciplined

When a full story spec is needed:

- use the exact template and section order declared by the convention
- keep content inside the allowed sections only
- include wireframe references only when they exist and are relevant
- include component description only when the convention or task needs it
- keep business rules, visibility rules, and data rules inside the allowed sections rather than inventing new headings

If the convention defines a strict story-spec structure, follow it exactly.

### 6. Verify and validate before finalizing

Check whether the story and AC are:

- clear
- scoped correctly
- source-grounded
- internally consistent
- testable
- free of duplicate or conflicting logic

Call out ambiguity, unsupported assumptions, missing source links, and decisions that still need owner confirmation.

## Deliverable rules

- Make every story artifact decision-oriented, not merely descriptive.
- Keep story scope tight and meaningful.
- Ensure every important statement has a clear source basis or explicit assumption.
- Write AC that can be implemented and tested without reinterpretation.
- Follow the convention-defined story template, AC format, and language exactly.
- Prefer concise, structured writing over long narrative explanation.

## Default output patterns

Unless the user asks for a specific format, prefer one of these:

- Story draft: story statement + short description + AC set
- Story rewrite: revised story + revised AC + notable scope clarifications
- Story spec: full convention-aligned story detail with allowed sections only
- AC rewrite pack: existing story + rewritten AC set + open issues
- Story split note: proposed split into multiple stories with rationale

## Anti-patterns

- Writing a story before understanding the underlying business need
- Cramming multiple flows or actors into one story without reason
- Writing vague AC that cannot be tested
- Restating the story as AC without adding acceptance boundaries
- Mixing confirmed behavior, assumptions, and speculation without labels
- Inventing story sections or AC formats outside the convention
- Adding requirements that have no source or approval basis
- Using elegant wording to hide unclear scope
