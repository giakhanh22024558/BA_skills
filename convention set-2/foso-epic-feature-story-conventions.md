# Epic / User Story / Feature — working convention

How to define, decompose, name, and document Epics, User Stories, and Features. **Applies to every project** that uses backlog analysis, feature definition, story writing, or story-spec work; a project may override specific paths or naming rules in its active BA convention.

## Definition

This convention defines the working rules for:

- separating `Epic -> User Story -> Feature`
- keeping backlog content focused on business capability rather than planning noise
- keeping feature and story wording clear, source-grounded, and implementation-relevant

This convention does **not** define ERD rules. It only covers Epic, User Story, Feature, and story-spec conventions.

## Scope

This convention applies to:

- business backlog analysis
- Epic / Story / Feature decomposition
- feature grouping and overlap review
- feature and story wording normalization
- Story detail positioning within backlog logic

## Core principles

1. The backlog should contain business capability content only. Do not mix in milestone planning, UAT, release readiness, hypercare, or delivery-plan tracking.
2. A User Story must express one concrete interaction or system capability for one concrete actor.
3. A Feature is a grouping layer under a Story, used to cluster related business sub-capabilities, subflows, or implementation-relevant behavior slices inside that Story's scope.
4. A Feature must be meaningful enough to organize work clearly, but not so broad that it becomes a second Epic or so small that it turns into field-level UI fragmentation.
5. Story and Feature wording must describe business behavior, not implementation detail.
6. Every Epic, Story, and Feature should stay traceable to a business source.

## Decomposition convention

### Epic -> User Story

When splitting User Stories under an Epic, prefer business action groups such as:

- view list
- view detail
- create
- edit
- delete
- assign or link
- monitor or look up

Rules:

- `view list` and `view detail` should normally remain separate Stories
- `view detail` and `edit` may stay together only when they belong to the same business screen and the same operating context
- a delete Story should keep true delete semantics; do not use delete wording for archive, deactivate, unpublish, or stop-using behavior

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

## Feature-type convention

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

### Acceptance Criteria

Acceptance Criteria should focus on:

- business logic
- verifiable behavior
- expected outcomes

Do not repeat content that is already directly visible from the wireframe or component description unless the logic itself must be explicitly testable.

When users provide additional audit notes, only add content that:

- is not already covered by the current sections
- still fits the approved Story scope, Feature grouping, design, and wireframe

If the new note conflicts with the confirmed design or scope, do not silently add it. Raise the conflict for confirmation first.

Recommended table:

| AC ID | Criterion | Test status |
|---|---|---|
| `AC-XXX-01` | `<acceptance criterion>` | `Not tested` |
| `AC-XXX-02` | `<acceptance criterion>` | `Not tested` |

## Audit note handling convention

When a user provides content to be “audited into” an existing story or spec:

1. Only add or change points that are not already covered in `Description`, `Wireframe`, `Component Description`, `Acceptance Criteria`, or the active conventions.
2. Only add points that still fit the confirmed design, wireframe, and approved scope.
3. Do not silently reintroduce excessive scope, redundant detail, or conflicting design intent.
4. If the audit input conflicts with the currently confirmed design, keep the confirmed content unchanged and raise a warning instead of silently rewriting the document.
5. Only add the conflicting content after explicit confirmation that scope or design has changed.

## Expected outcome

A backlog or story set follows this convention when:

1. Each Story clearly communicates which actor is doing what.
2. Each Feature clearly communicates what grouped sub-capability it represents under that Story.
3. Stories are neither missing nor overloaded relative to their approved business scope.
4. Features are neither missing nor so fragmented that they collapse into field-level UI detail.
5. Utility groupings such as search, filter, and sort are included where they materially belong.
6. Story detail files follow one consistent filename and section structure.
7. The backlog does not mix business capability with planning or release-management noise.

## Anti-patterns

- Mixing backlog business scope with milestone or release-planning content
- Writing Stories that are too broad, too vague, or that mix multiple unrelated actions
- Writing Features that are too small, too vague, or too UI-fragmented
- Writing Stories as field lists instead of business actions
- Using implementation wording instead of business behavior
- Using `User` as the main actor when a more precise actor exists
- Creating unsupported scope during audit or rewrite work
- Inventing extra story-detail sections outside the approved structure
- Silently applying audit notes that conflict with confirmed design or scope

## Cross-references

- [foso-ac-writing.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-2/foso-ac-writing.md) — AC wording and sheet-level rules
- [foso-feature-spec-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-2/foso-feature-spec-conventions.md) — convention for writing Feature specification files
- [features-spec.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/features-spec.md) — skill for feature definition and supporting spec work
- [user-story-acceptance-criteria.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/user-story-acceptance-criteria.md) — skill for Story and AC writing
- [business-audit.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/business-audit.md) — skill for checking whether backlog, stories, and specs still match approved business sources
