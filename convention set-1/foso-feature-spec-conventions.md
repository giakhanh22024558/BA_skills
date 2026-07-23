# Feature spec - working convention

How to create and maintain Feature specification files. **Applies to every project** that writes Feature-level specification documents; a project may override specific paths, filenames, or section rules in its active BA convention.

## Definition

A Feature spec is a **structured document that explains one Feature's business intent, scope, rules, end-to-end flow, wireframe references, and component-level meaning**.

This convention exists so Feature specs:

- stay consistent across the project
- remain grounded in approved business sources
- do not duplicate Story-detail structure unnecessarily
- provide enough detail for design, engineering, and audit review

## Scope

This convention applies to:

- Feature specification files
- Feature-level description and scope notes
- Feature-level wireframe references
- Feature-level component description tables

## File naming convention

Feature spec files should follow this filename pattern:

```text
FEATURE-xxx--short-code.md
```

Rules:

- `FEATURE-xxx` is the canonical Feature ID and must appear first for stable sorting and searching
- `short-code` is a short contextual code such as `course-list`, `course-create`, or `course-publishing-status`
- internal business references inside the document must still use the canonical Feature ID such as `FEATURE-011`, not the filename slug

## Feature spec structure convention

Use the following sections only when writing a real Feature spec file:

- `History`
- `Feature Brief`
- `Feature Details`

Do not invent extra sections such as:

- business source notes
- related feature appendices
- assumptions sections outside the approved structure
- design guidance blocks outside the approved structure

Inside `Feature Details`, when a Feature contains meaningful rule-driven behavior, prefer separating `Business Rules` and `System Behavior` instead of mixing both into one generic rule block.
Inside `Feature Details`, `End-to-End Flow`, `Business Rules`, and `System Behavior` are mandatory sections for every Feature spec.

## Feature spec section rules

### Feature Brief

`Feature Brief` is the high-level alignment block. It should help BA, Designer, Developer, QA, and stakeholders understand the business purpose before they read detailed logic.

`Feature Brief` must include one table with these rows:

1. `Objective` - the core business objective of this Feature
2. `Relevant Users` - the actors involved, aligned with the core actors recognized by the system
3. `Triggers` - the user actions, system events, or business situations that trigger use of this Feature
4. `Expected Outcome` - the expected business or user result
5. `Scope` - the exact scope boundary of the Feature; enforce this carefully to avoid drift

Recommended table:

| Item | Content |
|---|---|
| `Objective` | `<core business objective>` |
| `Relevant Users` | `<actors involved>` |
| `Triggers` | `<user actions / system events / business triggers>` |
| `Expected Outcome` | `<expected result>` |
| `Scope` | `<in-scope boundary>` |

Rules:

- `Objective` must describe why this Feature exists, not merely restate the title
- `Relevant Users` must use the approved actor vocabulary of the project
- `Triggers` must make clear how or when the Feature begins
- `Expected Outcome` must describe what success looks like
- `Scope` must be explicit enough to stop uncontrolled expansion
- keep the brief concise and business-facing

### Feature Details

`Feature Details` contains the implementation-relevant business detail for the Feature.

This section must include:

- `End-to-End Flow`
- `Business Rules`
- `System Behavior`

This section may also include, when relevant:

- `Wireframe`
- `Component Description`

### End-to-End Flow

This block is mandatory for every Feature spec.

Use a Mermaid diagram as the default format to describe one full Feature flow. Prefer `flowchart TD` unless another Mermaid diagram type is clearly more suitable for the behavior being modeled.

Example:

```mermaid
flowchart TD
    A[View course detail] --> B[Choose register]
    B --> C[Select batch or schedule]
    C --> D{Seats available?}
    D -- Yes --> E[Enter learner information]
    D -- No --> F[Join waiting list]
    E --> G[Apply discount code]
    G --> H[Choose payment method]
    H --> I{Payment result}
    I -- Success --> J[Create registration and send confirmation]
    I -- Failure --> K[Retry payment or change method]
```

A good end-to-end flow should show:

- starting point
- ending point
- acting user or actor
- user actions
- system responses
- decision points
- exception flows
- return or retry flows
- involved external systems when relevant

Do not draw only the happy path when the Feature contains meaningful alternatives or failure handling.

### Wireframe

Include this block only when the Feature genuinely needs wireframe reference.

Preferred format:

- screen title
- link to the exact reference HTML file

If the Feature has no wireframe, omit the whole `Wireframe` block.

### Component Description

Include this block only when the Feature has a wireframe or needs pre-wireframe component-level specification.

Rules:

- do not describe generic layout elements such as sidebar, breadcrumb, page title, or structural wrappers unless they create a distinct business requirement
- for non-input components such as buttons, tabs, labels, links, text blocks, and action menus, the `Attribute` column may remain blank
- keep the table focused on business meaning, validation, condition, and behavior
- only include components that materially belong to the Feature scope

Recommended table:

| No./ID | Name / Label | Type | Attribute | Description |
|---|---|---|---|---|
| `1` | `<display name>` | `Text` | `Required`, `Unique`, `Max_255_char` | `<business meaning, condition, value rule, validation>` |
| `2` | `<display name>` | `Selection (Single)` |  | `<business meaning, condition, value rule, validation>` |

### Business Rules

This block is mandatory for every Feature spec.

Use it to capture the rule-driven business constraints that must stay true regardless of screen, UI, or technical implementation.

Business Rules should describe:

- what must be true
- what is allowed or not allowed
- what condition governs eligibility, validity, or business state

Business Rules must not depend on:

- one specific UI layout
- one specific component state
- one specific implementation approach

Recommended table:

| ID | Business Rule |
|---|---|
| `BR-01` | `Only batches with status Open for Enrollment may be registered` |
| `BR-02` | `A user cannot register if the batch has reached maximum capacity` |
| `BR-03` | `One learner cannot have two active enrollments in the same batch` |
| `BR-04` | `The batch must still be within the registration period` |
| `BR-05` | `When a batch is full, the system may allow joining a waiting list if that configuration is enabled` |

### System Behavior

This block is mandatory for every Feature spec.

Use it to show how the system responds once Business Rules are applied.

System Behavior should describe:

- the condition or trigger
- the visible or functional system response
- the expected handling when a rule passes or fails

This section helps BA, Designer, Developer, and QA align on the same applied logic.

Recommended table:

| ID | Condition | System Behavior |
|---|---|---|
| `SB-01` | `Batch has available seats and registration is open` | `Show the batch selection button` |
| `SB-02` | `Batch is full and waiting list is enabled` | `Disable direct registration and show the Join waiting list button` |
| `SB-03` | `Batch is full and waiting list is disabled` | `Disable all registration actions` |
| `SB-04` | `Batch registration period has ended` | `Show Registration closed status` |
| `SB-05` | `Batch becomes full at submit time` | `Do not create the registration and require the user to choose another batch` |

### Why Business Rules and System Behavior must be separated

Separating `Business Rules` and `System Behavior` reduces these recurring problems:

- developers infer behavior on their own
- designers produce UI that does not match business logic
- QA lacks a stable expected result
- BA has to answer the same interpretation question repeatedly

Use this split whenever the Feature contains non-trivial eligibility rules, state-dependent behavior, enrollment logic, approval logic, or similar business-controlled flows.

## Audit note handling convention

When a user provides content to be audited into an existing Feature spec:

1. Only add or change points that are not already covered in `Feature Brief`, `Business Rules`, `System Behavior`, `End-to-End Flow`, `Wireframe`, `Component Description`, or the active conventions.
2. Only add points that still fit the confirmed design, wireframe, Story grouping, and approved scope.
3. Do not silently reintroduce excessive scope, redundant detail, or conflicting design intent.
4. If the audit input conflicts with the currently confirmed scope or design, keep the confirmed content unchanged and raise a warning instead of silently rewriting the document.
5. Only add the conflicting content after explicit confirmation that scope or design has changed.

## Expected outcome

A Feature spec follows this convention when:

1. The filename follows one consistent Feature naming structure.
2. The `Feature Brief` clearly explains objective, users, triggers, expected outcome, and scope.
3. The `Feature Details` always include `End-to-End Flow`, `Business Rules`, and `System Behavior`.
4. Business Rules and System Behavior are clearly separated rather than mixed into one ambiguous rule block.
5. The end-to-end flow explains the full business path, not just isolated steps.
6. Mermaid is used as the default format for Feature flow visualization.
7. Wireframe and component references appear only when they materially belong to the Feature.
8. The document stays grounded in approved business sources and does not inflate scope.

## Anti-patterns

- Writing a Feature spec as a duplicate of a Story-detail file
- Mixing multiple unrelated Features into one spec file
- Using the spec to add unsupported scope
- Inventing extra sections outside the approved structure
- Writing a weak Feature Brief that does not control scope
- Omitting `End-to-End Flow`, `Business Rules`, or `System Behavior`
- Mixing business constraints and system reactions into one ambiguous rule list
- Using text-only flow when the Feature has meaningful decision points, branching, or failure handling that should be diagrammed
- Listing generic layout components with no business relevance
- Silently applying audit notes that conflict with confirmed scope or design

## Cross-references

- [foso-epic-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-epic-conventions.md) - backlog decomposition and Epic-level scope logic
- [agile.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/agile.md) - execution skill for Epic, Feature, Story, and AC definition
- [business-audit.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/business-audit.md) - audit skill for checking whether Feature specs still match approved business sources
