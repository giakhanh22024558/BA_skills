# User Story and Acceptance Criteria — working convention

How to define, document, and review User Stories plus Acceptance Criteria. **Applies to every project** that uses Story-level specification and AC writing; a project may override specific paths, naming rules, or language rules in its active BA convention.

## Definition

This convention defines the working rules for:

- writing User Stories under an Epic
- grouping Features under a Story
- creating Story detail files
- writing Acceptance Criteria in a consistent format
- keeping Story and AC wording clear, source-grounded, and testable

## Scope

This convention applies to:

- User Story writing
- Story detail files and Story-spec structure
- Feature grouping under a Story
- Acceptance Criteria writing
- Story-level audit and refinement work

## Core principles

1. A User Story must express one concrete interaction or system capability for one concrete actor.
2. A Feature is a grouping layer under a Story, used to cluster related business sub-capabilities, subflows, or implementation-relevant behavior slices inside that Story's scope.
3. A Feature must be meaningful enough to organize work clearly, but not so small that it collapses into field-level UI detail.
4. A User Story should be sliced from the Feature flow into a smaller user-centered value slice, not copied mechanically from one screen or one UI block.
5. A User Story should be small enough to be completed end-to-end within one Sprint while still delivering a testable behavior.
6. Story and Feature wording must describe business behavior, not implementation detail.
7. Every Story, Feature, and AC should stay traceable to a business source.

## Story decomposition convention

### Vertical slicing rule

Use vertical slicing when splitting a Feature into User Stories.

That means each Story should represent one small but complete user-visible behavior slice, including:

- the user intent
- the business condition
- the system response
- the outcome that can be verified

Do not split a Story horizontally into separate pieces such as:

- screen shell first
- form later
- popup later
- validation later
- success state later

unless the business value truly separates that way.

A Story is healthier when it delivers one coherent behavior that can be reviewed, implemented, and tested as a whole.

### User Story -> Feature

Each Feature under a Story should represent:

- one meaningful sub-capability, business slice, or grouped behavior inside the Story
- one coherent scope area that helps explain how the Story is delivered
- one grouping that stays below Story level and above raw component or field detail

Preferred patterns:

- Story: `System Admin can view the course list`
  Feature groups under that Story may include:
  - list display
  - search
  - filter
  - sort
- Story: `Academic Staff can create a course in the system UI`
  Feature groups under that Story may include:
  - basic information
  - validation rules
  - publishing status handling

Avoid:

- field-level inventory disguised as a Feature
- one Feature that mixes several unrelated sub-capabilities
- implementation-driven Feature wording

### Story wording rule

A complete Story may use the familiar structure:

- `As an <actor>, I want <action or capability>, so that <outcome or value>`

This can be written flexibly in either English or Vietnamese as long as:

- the actor is explicit
- the capability is explicit
- the user or business value is understandable

Do not force rigid wording when a lighter form is clearer, but do not lose actor, action, or value.

### Do not split Stories mechanically by screen

Do not create Story sets like:

- build registration screen
- build payment screen
- build success popup

when those are only UI fragments of one larger user behavior.

Prefer Stories that represent complete user value or complete testable behavior. A Story should describe what the user can accomplish, not merely which screen exists.

Use INVEST thinking as the guardrail:

- independent enough to plan
- negotiable enough to refine
- valuable to the user or business
- estimable by the team
- small enough for one Sprint
- testable through observable outcomes

## Feature-type convention inside a Story

### List-story Features

A list-style Story should usually consider whether it needs Feature groups for:

- view list
- search
- filter
- sort

These utility Stories may use a shared actor label such as `User` only when the real actors are a permission-qualified group such as `Admin`, `Academic Staff`, `Teacher`, or `Learner`.

These utility groupings still stay under the parent Story rather than becoming independent Stories unless the scope truly changes.

### Detail-story Features

A detail Story should check whether its Feature groups need to cover:

1. the entity's core information
2. the child information blocks or related business blocks that the approved source explicitly expects on the detail screen
3. which actor truly has permission to view it

Do not automatically create separate Features for every child information block unless the business scope clearly requires it.

If the detail screen also supports editing in the same business context, `view detail + edit` may remain inside one Story, with Features used only to organize the sub-capabilities within it.

### Create-story Features

Create Stories should clarify the operating context.

Preferred pattern:

- `... can create ... in the system UI`

This avoids ambiguity between:

- manual UI creation
- import
- automated synchronization
- external API creation

Under the Story, Features may then group the create flow into business slices such as data entry, validation, assignment, or status handling where that grouping adds clarity.

### Edit-story Features

Edit Stories may include Feature groups for:

- editing core entity information
- editing directly related information that truly belongs in the same screen context

Do not let an edit Story absorb deeper child-domain management if that child domain already deserves its own Story.

### Delete-story Features

Use delete wording only for actual deletion at Story level.

Do not reuse delete for:

- deactivate
- archive
- unpublish
- suspend
- stop using

If those behaviors exist, define them as separate Stories.

## Actor convention

Preferred business actors include:

- `Admin`
- `Academic Staff`
- `Teacher`
- `Learner`
- `System`

### When `User` is acceptable

Use `User` only as a grouped label for utility Stories such as:

- search
- filter
- sort
- look up

Do not use `User` as the primary actor label for core Stories such as create, edit, delete, assign, enroll, attendance, or other core business operations when a more precise actor exists.

## Overlap review convention

When two Stories look similar, check in this order:

1. Is one a list Story while the other is a detail Story?
2. Is one Story mixing in content that actually belongs to a related but separate scope?
3. Is one Story absorbing the scope of a child Story that should stay independent?

When two Features under the same Story look similar, check:

1. whether they are actually just two parts of the same grouped behavior
2. whether one Feature is duplicating another Feature's scope
3. whether the grouping has dropped too low and become UI-fragment detail instead of business grouping

Approved logic examples:

- `View course list` is its own Story
- `View and edit course detail` may be its own Story when the operating context is unified
- utility groups such as search, filter, and sort may live as Features under the parent list Story
- a child information block does not automatically need a separate Feature if it only appears as part of the parent Story scope

## Story detail file convention

Story detail files should follow this filename pattern:

```text
STORY-xxx--short-code.md
```

Rules:

- `STORY-xxx` is the canonical Story ID and must appear first for stable sorting and searching
- `short-code` is a short contextual code such as `admin-course-list` or `admin-course-assignment-create`
- internal business references inside the document must still use the canonical Story ID such as `STORY-011`, not the filename slug

## Story detail structure convention

Use the following sections only when writing a real story detail file:

- `History`
- `Description`
- `Preconditions`
- `Main Flow`
- optional `Alternative Flow`
- `Postconditions`
- optional `Wireframe`
- optional `Component Description`
- `Acceptance Criteria`

Do not invent extra sections such as:

- business source notes
- related story appendices
- assumptions sections outside the approved structure
- design guidance blocks outside the approved structure

## Story detail section rules

### Description

Write a short business-facing description in plain language.

Focus on:

- the purpose of the Story
- the business value
- the user outcome

Do not repeat Epic, Story, and Feature metadata unnecessarily.

### Preconditions

Use this section to describe what must already be true before the Story starts.

Typical content:

- required role or permission
- required business state
- required data existence
- required upstream completion

Keep Preconditions focused on entry conditions, not on downstream system reaction.

### Main Flow

Use this section to describe the normal flow step by step.

Main Flow should make clear:

- who performs the step
- what the user does
- how the system responds
- what progression moves the Story toward completion

You may use structured numbered steps instead of a diagram when that is the clearest way to explain the flow.

### Alternative Flow

Use this section when the Story has meaningful branch behavior, exception handling, or valid alternate paths.

Examples:

- a seat becomes unavailable
- a payment attempt fails
- required information is missing
- the actor changes a prior selection

Do not force this section when no meaningful branch exists, but do not omit it when business behavior clearly changes.

### Postconditions

Use this section to describe what must be true after the Story completes or exits.

Typical content:

- saved state
- updated business record
- status transition
- generated output
- notification or confirmation result

Postconditions should describe the resulting state, not retell the full flow.

### Wireframe

Include this section only when the Story genuinely needs a wireframe reference.

Preferred format:

- screen title
- link to the exact reference HTML file

If the Story has no wireframe, omit the whole `Wireframe` section.

### Component Description

Include this section only when the Story has a wireframe or needs pre-wireframe component-level specification.

Rules:

- do not describe generic layout elements such as sidebar, breadcrumb, page title, or structural wrappers unless they create a distinct business requirement
- for non-input components such as buttons, tabs, labels, links, text blocks, and action menus, the `Attribute` column may remain blank
- keep the table focused on business meaning, validation, condition, and behavior

Recommended table:

| No./ID | Name / Label | Type | Attribute | Description |
|---|---|---|---|---|
| `1` | `<display name>` | `Text` | `Required`, `Unique`, `Max_255_char` | `<business meaning, condition, value rule, validation>` |
| `2` | `<display name>` | `Selection (Single)` |  | `<business meaning, condition, value rule, validation>` |

## Acceptance Criteria writing convention

### Definition

AC is the **set of criteria that determine when a User Story is "Done"** — it describes observable behavior of the feature and is **verifiable by QA**. It answers: "when the user does X on this screen, how must the system respond?"

Acceptance Criteria should confirm outcomes, not retell the entire UI or rewrite the whole Story flow in screen-by-screen detail.

### Two supported formats — pick one per project

The project supports **two equally first-class AC writing formats**. Pick one per project via the active project convention.

| Convention key | Format | Pattern | Example |
|---|---|---|---|
| `ac_writing.language: en` | **English (GWT)** | `Given [precondition], when [action], then [result]` | `Given a missing required field, when clicking Save, then the Save button is disabled` |
| `ac_writing.language: vi` | **Vietnamese** | `Neu [precondition], khi [action] thi [result]` / `Khi [action], thi [result]` / `Neu [condition], thi [result]` | `Neu thieu field bat buoc, thi nut Luu disable` |

Do not mix the two formats within one file.

### Eliding clauses

For a simple criterion that is just a verifiable assertion, all three clauses are not required. Drop the leading `Given/When` or `Neu/Khi` when there is no real precondition.

### 6 principles for writing AC

1. **Verifiable** — QA must know how to test it and answer pass/fail.
2. **One AC = one condition** — split lines so each behavior can be validated independently.
3. **Describe what, not how** — define behavior, not implementation.
4. **Observable behavior** — focus on what the system does, not internal technical detail.
5. **Cover happy path and edge cases** — error, empty, duplicate, unauthorized, and state-related cases are commonly missed.
6. **Enough for the sprint** — AC is working specification, not decorative prose.

### Acceptance Criteria versus Business Rules

Acceptance Criteria answers:

- how do we confirm this Story was built correctly?

Business Rules answer:

- what rule must always remain true?

The two are related, but they do not replace each other.

- Business Rules define the governing logic.
- Acceptance Criteria define how the Story outcome is verified when that logic is applied.

Do not use AC as a substitute for a Business Rule catalog, and do not use Business Rules as a substitute for Story-level verification.

### DO NOT put in AC

| Content | Where it belongs |
|---|---|
| Static field list, layout, colors | Wireframe / design |
| Implementation approach | Technical design |
| Business rules spanning multiple screens | Business Rule catalog |
| Role-based permissions | Permission Matrix |
| Date formats, toast styling | UX Guidelines |

Do not list "the screen has fields A, B, C" as AC unless the field presence itself is conditional business behavior.

Do not turn AC into a full UI walkthrough. AC should confirm the outcome of the Story, not document every visible widget.

### Canonical example

#### English (`ac_writing.language: en`)

```text
Given all required fields are filled, when clicking Save, then create the matter and navigate to the detail page
Given a missing required field, then the Save button is disabled
The creator is auto-assigned as Case Manager and Client Manager
Given a lawyer assignee is picked, then the dropdown only shows users in the same department
```

#### Vietnamese (`ac_writing.language: vi`)

```text
Neu cac field bat buoc da dien, khi nhan Luu thi tao vu viec va chuyen trang chi tiet
Neu thieu field bat buoc, thi nut Luu disable
Nguoi tao tu dong duoc gan lam Case Manager va Client Manager
Neu chon luat su phu trach, thi dropdown chi hien nguoi cung phong ban
```

### Switching language mid-project

Not recommended, but if necessary:

1. update the active project convention language value
2. translate all existing AC rows in one pass
3. keep the same AC IDs

### Story-level Acceptance Criteria table

| AC ID | Criterion | Test status |
|---|---|---|
| `AC-XXX-01` | `<acceptance criterion>` | `Not tested` |
| `AC-XXX-02` | `<acceptance criterion>` | `Not tested` |

### Scenario-style example

```gherkin
Scenario: Register to a batch with available seats

Given the course is open for registration
And the batch has at least one available seat
When the user selects the batch
And continues registration
Then the batch is saved into the registration session
And the user is moved to the information entry step
```

```gherkin
Scenario: Batch becomes full during registration

Given the user already selected a batch that previously had available seats
And the batch reaches capacity before the user continues
When the user confirms the selection
Then the system does not save the batch
And the system informs the user that the batch is full
And the system requires the user to choose another batch
```

Use scenario-style AC when the Story contains state-dependent behavior, branching outcomes, or timing-sensitive validation.

### Test status values

| Value | Meaning |
|---|---|
| `Not tested` | Not yet tested by QA |
| `Passed` | Tested by QA, passing |
| `Failed` | Tested by QA, failing |
| `Blocked` | Cannot be tested because of a blocker |

## Audit note handling convention

When a user provides content to be audited into an existing Story or AC spec:

1. Only add or change points that are not already covered in `Description`, `Wireframe`, `Component Description`, `Acceptance Criteria`, or the active conventions.
2. Only add points that still fit the confirmed design, wireframe, and approved scope.
3. Do not silently reintroduce excessive scope, redundant detail, or conflicting design intent.
4. If the audit input conflicts with the currently confirmed design, keep the confirmed content unchanged and raise a warning instead of silently rewriting the document.
5. Only add the conflicting content after explicit confirmation that scope or design has changed.

## Expected outcome

A Story and AC set follows this convention when:

1. Each Story clearly communicates which actor is doing what.
2. Each Feature clearly communicates what grouped sub-capability it represents under that Story.
3. Stories are neither missing nor overloaded relative to their approved business scope.
4. Features are neither missing nor so fragmented that they collapse into field-level UI detail.
5. Utility groupings such as search, filter, and sort are included where they materially belong.
6. Story detail files follow one consistent filename and section structure.
7. Preconditions, Main Flow, Alternative Flow, and Postconditions make the Story behavior understandable without ambiguity.
8. Acceptance Criteria are testable, source-grounded, outcome-focused, and consistently formatted.

## Anti-patterns

- Mixing backlog business scope with milestone or release-planning content
- Writing Stories that are too broad, too vague, or that mix multiple unrelated actions
- Splitting Stories mechanically by screen, popup, or layout fragment instead of by user value
- Writing Features that are too small, too vague, or too UI-fragmented
- Writing Stories as field lists instead of business actions
- Using implementation wording instead of business behavior
- Using `User` as the main actor when a more precise actor exists
- Creating unsupported scope during audit or rewrite work
- Inventing extra story-detail sections outside the approved structure
- Mixing English and Vietnamese AC formats in one file
- Using AC to describe the entire UI instead of confirming the result
- Using AC as a substitute for Business Rules
- Writing AC that cannot be tested or that simply restates the Story title
- Silently applying audit notes that conflict with confirmed design or scope

## Cross-references

- [foso-epic-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-epic-conventions.md) — Epic decomposition and Epic-level scope logic
- [foso-feature-spec-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-feature-spec-conventions.md) — convention for writing Feature specification files
- [agile.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/agile.md) — execution skill for Epic, Feature, Story, and AC definition
- [business-audit.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/business-audit.md) — audit skill for checking whether Stories and AC still match approved business sources
