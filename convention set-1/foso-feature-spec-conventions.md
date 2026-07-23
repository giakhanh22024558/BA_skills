# Feature spec — working convention

How to create and maintain Feature specification files. **Applies to every project** that writes Feature-level specification documents; a project may override specific paths, filenames, or section rules in its active BA convention.

## Definition

A Feature spec is a **structured document that explains one Feature's business scope, sub-capabilities, rules, wireframe references, and component-level meaning**.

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
- `Description`
- optional `Wireframe`
- optional `Component Description`

Do not invent extra sections such as:

- business source notes
- related feature appendices
- assumptions sections outside the approved structure
- design guidance blocks outside the approved structure

## Feature spec section rules

### Description

Write a short business-facing description in plain language.

Focus on:

- the purpose of the Feature
- the business value
- the grouped capability or scope covered by the Feature
- the important scope boundary when needed

Do not repeat Epic, Story, and Feature metadata unnecessarily.

### Wireframe

Include this section only when the Feature genuinely needs wireframe reference.

Preferred format:

- screen title
- link to the exact reference HTML file

If the Feature has no wireframe, omit the whole `Wireframe` section.

### Component Description

Include this section only when the Feature has a wireframe or needs pre-wireframe component-level specification.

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

## Audit note handling convention

When a user provides content to be audited into an existing Feature spec:

1. Only add or change points that are not already covered in `Description`, `Wireframe`, `Component Description`, or the active conventions.
2. Only add points that still fit the confirmed design, wireframe, Story grouping, and approved scope.
3. Do not silently reintroduce excessive scope, redundant detail, or conflicting design intent.
4. If the audit input conflicts with the currently confirmed scope or design, keep the confirmed content unchanged and raise a warning instead of silently rewriting the document.
5. Only add the conflicting content after explicit confirmation that scope or design has changed.

## Expected outcome

A Feature spec follows this convention when:

1. The filename follows one consistent Feature naming structure.
2. The document explains one coherent Feature scope.
3. The visible sections stay within the approved structure.
4. Wireframe and component references appear only when they materially belong to the Feature.
5. The document stays grounded in approved business sources and does not inflate scope.

## Anti-patterns

- Writing a Feature spec as a duplicate of a Story-detail file
- Mixing multiple unrelated Features into one spec file
- Using the spec to add unsupported scope
- Inventing extra sections outside the approved structure
- Listing generic layout components with no business relevance
- Silently applying audit notes that conflict with confirmed scope or design

## Cross-references

- [foso-epic-feature-story-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-epic-feature-story-conventions.md) - backlog decomposition and Epic / Story / Feature logic
- [features-spec.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/features-spec.md) - execution skill for Feature definition and supporting spec work
- [business-audit.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/business-audit.md) - audit skill for checking whether Feature specs still match approved business sources
