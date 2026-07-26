---
name: diagram/wireframe
description: Draw low-fidelity UI wireframes (screen mockups) as self-contained HTML, for new or changed screens derived from requirements / change requests / Q&A. Each wireframe must stay fully grounded in project sources such as specs, stories, AC, SRS, and approved clarifications; do not add unsupported elements or content with no display value. Design assumptions live in the companion .md and the dev team builds against them. Lightweight inline JS may demo state changes (lock-on-status, toggle panels, add/remove rows). Screens can be packaged for client review as a consolidated Markdown (snapshots + spec + assumptions) for Confluence. Use when the user asks to draw/mock up a screen, visualize a UI change from a CR, or produce client-facing wireframes. Not for data ERDs (use diagram/erd) or system architecture (use diagram/architecture).
---

# Wireframe diagram sub-skill

Use this skill to produce low-fidelity wireframes that clarify structure, flow, and behavior without drifting into visual design or undocumented product logic.

The output of this skill is a decision-ready wireframe package:

- a self-contained HTML wireframe
- a companion `.md` component spec
- explicit assumptions recorded in the convention-defined location
- optional client-review packaging when the task needs review material

## Workflow

1. Frame the screen change.
2. Present the proposed layout and component plan for approval.
3. Choose the right source and convention path.
4. Produce only the wireframe artifacts needed to move design and delivery forward.
5. Keep structure, assumptions, traceability, and navigation explicit.

## Step 1: Frame the wireframe assignment

Start every wireframe task by answering:

- What requirement, story, CR, SRS section, or clarification triggered this screen work?
- Is the request for a net-new screen, an update to an existing screen, a modal split, or a state split?
- Which user, site, or role is this screen for: admin, teacher, student, or another declared context?
- What needs to become clearer through the wireframe: layout, field set, CTA behavior, state logic, navigation, or scope impact?
- What artifact is actually needed now: one HTML screen, a modal, a state variant, a component-spec doc, or a client-review package?

If the request is underspecified, make only the minimum assumptions needed to continue and record them explicitly.

### Mandatory layout preview in the plan

Before creating or editing any wireframe artifact, always include a simple ASCII layout preview in the proposed plan. The preview must make the intended content hierarchy reviewable before implementation.

For each visible region in the ASCII layout, state:

- the region's business purpose and content
- the layout pattern, such as header, sidebar-content, single column, split panel, grid, table area, or modal
- the components planned for that region
- which components are required in that region versus conditionally shown by state, permission, or data
- important navigation, visibility, permission, or state behavior when applicable
- the approved source or explicit assumption supporting each meaningful component

Keep the preview structural and low-fidelity. Use concise labels instead of decorative detail. Example:

```text
+--------------------------------------------------+
| Header: Breadcrumb | Page title | Primary action |
+----------------------+---------------------------+
| Filter sidebar       | Main content              |
| - Search input       | - Summary cards           |
| - Select filters     | - Data table              |
| - Reset button       | - Pagination              |
+----------------------+---------------------------+
```

Accompany the ASCII preview with a compact content-to-component map:

| Region | Content purpose | Layout | Components |
|---|---|---|---|
| Header | Context and primary action | Horizontal header | Breadcrumb, title, primary button |
| Filter sidebar | Narrow the visible records | Fixed side panel | Search input, select filters, reset button |
| Main content | Summarize and browse records | Vertical content stack | Summary cards, data table, pagination |

Treat this approved layout preview and content-to-component map as the implementation contract for the wireframe.

After approval:

- do not add extra sections, containers, or components that were not included in the approved plan
- do not insert decorative summary blocks, helper panels, side content, or extra CTA groups just to make the screen feel fuller
- do not silently promote a conditional component into a default visible component
- if implementation reveals that a missing component is genuinely required, pause and raise it as a plan change instead of adding it silently

Do not start the HTML or companion-spec implementation until this layout and component plan has been presented and approved under the active project approval rules.

## Step 2: Choose the path

Use convention-driven routing only:

- First find the active wireframe convention or project source-of-truth that declares where wireframes, references, templates, snapshots, review outputs, and assumption logs live.
- First resolve the system-design source declared by the convention. Treat the convention-defined design tokens, shared CSS, typography, spacing, component patterns, and visual foundations as mandatory for that project.
- Follow those declared paths exactly. Treat the convention-defined paths as mandatory, even if older skill examples use a different folder structure.
- Do not hard-code or assume fixed locations such as `input/`, `output/`, `context/`, `common/`, or a skill-local `templates/` folder unless the convention maps work there.
- Route by artifact type using the convention-defined locations:
  - reference inputs such as screenshots, SRS figures, prior wireframes, and legacy samples
  - system-design sources such as shared CSS, token definitions, layout foundations, and component styling references
  - HTML shell or template sources
  - component spec structure, template, and destination
  - snapshot and client-review packaging destinations
  - related navigation targets and linked wireframe files
- If the convention does not declare a needed path, raise the gap explicitly and use the nearest approved project source instead of inventing a new folder rule.

## Step 3: Run the core wireframe workflow

### 1. Understand the screen before drawing

Do not jump straight into boxes and labels. First identify:

- the business purpose of the screen
- the primary user action or decision
- the required data inputs and outputs
- the important states, conditions, and visibility rules
- the upstream and downstream navigation
- the source for every meaningful component, label, CTA, and displayed content
- the assumptions that still need validation

Every screen element with business meaning should be traceable back to a source requirement, story, or approved assumption.
Do not add text, buttons, blocks, stats, helper copy, or decorative elements unless they are supported by a source or are clearly required by the convention-defined system design.

### 2. Design the wireframe approach

Before drawing, define:

- whether this should be a new screen, a revision, a modal, or a separate state file
- the sections the screen needs
- the minimal component set needed to express the interaction
- whether the screen needs a companion assumption list
- which system-design assets and component patterns the convention requires for this project
- which component-spec structure the convention requires for this project
- whether the result is for internal build alignment or client-facing review
- which layout options best support user scanning, task completion, and content hierarchy without changing the underlying business meaning
- how specification wording, labels, statuses, helper text, and CTA text should be translated into user-facing UI language

Keep the wireframe low-fidelity. The goal is structural clarity, not polished UI styling.
Even in low fidelity, the wireframe must still follow the project's convention-defined system design rather than introducing ad hoc styling or a parallel component language.
You may be creative in layout, grouping, hierarchy, spacing, and information flow when that improves usability, as long as every displayed element remains grounded in source material or in the convention-defined design system.

### 3. Convert raw requirements into screen structure

Turn source material into explicit screen structure:

- top-level sections
- fields and displayed data
- CTAs and interaction points
- conditions that show, hide, enable, or disable components
- empty states, warning states, and alternate states when needed
- the source basis for each meaningful component and content block
- the user-facing wording approach for labels, button text, status text, helper text, and empty-state text

Use one file per meaningful screen state when business logic changes what the user can see or do.
When choosing component forms, labels, and visual patterns, reuse the convention-defined system-design patterns for that project instead of inventing new ones.
When choosing layout, explore arrangements that improve readability, reduce cognitive load, and make the main task easier to complete, but do not introduce unsupported UI content just to fill space or make the screen feel richer.

When converting specification content into on-screen text:

- do not copy requirement sentences, BA wording, AC wording, or raw business-rule language directly into the UI
- rewrite labels, helper text, statuses, and CTA wording into concise, user-facing language that fits real usage on the screen
- keep the business meaning intact while changing the presentation style so the UI reads like a product, not like a requirement document
- preserve exact original wording only when the approved source explicitly requires a fixed message, warning, legal text, system notification, or validation message

### 4. Choose the lightest wireframe format that increases clarity

Use:

- a standalone page wireframe for full-screen flows
- a modal wireframe when the interaction is truly modal
- a separate state wireframe when business state changes behavior materially
- a component spec table when behavior, rules, or assumptions need explicit explanation
- a small inline script only when a tiny state demo is materially clearer than static layout alone

Every wireframe artifact must answer a question that plain text alone would answer less clearly.

### 5. Keep source traceability and content discipline explicit

- Ensure every meaningful component, label, CTA, table column, summary metric, helper text, and displayed value can be traced to a source such as a spec, story, AC, SRS, approved clarification, or an explicit assumption.
- Keep the HTML free of prose notes and long explanations that do not belong in the user-facing screen.
- Put behavior, rules, and assumptions into the companion `.md`, not into visible UI copy.
- Treat the approved layout preview and content-to-component map as binding. The rendered wireframe should not go beyond that approved structure unless a new change is explicitly approved.
- Write the companion `.md` using the exact component-spec structure declared by the convention. Do not invent new headings, new tables, new column orders, or a custom spec format when the project convention already defines one.
- If a detail is uncertain, record it as an explicit assumption rather than hiding it inside the layout.
- Remove or question any element that has no clear source, no business purpose, or no real value when displayed to the user.
- Rewrite visible UI wording into product-appropriate language unless the source explicitly mandates exact displayed text.

### 6. Manage assumptions and navigation explicitly

For any non-trivial screen, maintain:

- a single source of assumptions in the convention-declared location
- explicit navigation between related wireframe files
- separate files for separate business states or modal contexts where required
- consistent naming and placement according to the convention
- strict alignment with the convention-defined system design and component-spec structure

Development proceeds against these assumptions unless the project explicitly requires a separate approval gate.

### 7. Package review output when needed

When the wireframe is meant for review:

- render visual snapshots in the convention-declared snapshot location
- assemble the client-facing review document in the convention-declared review-output location
- include only the level of spec and assumption detail appropriate for the audience
- keep links, filenames, and relative references consistent with the review package structure

## Deliverable rules

- Always present an ASCII layout preview and content-to-component map in the plan before implementation.
- Make every wireframe artifact decision-oriented, not merely illustrative.
- Keep the HTML self-contained and low-fidelity.
- Show only supported or explicitly assumed behavior.
- Separate visible UI structure from explanatory notes.
- Keep sources, assumptions, and linked specs consistent.
- Follow convention-defined paths and naming exactly.
- Follow the convention-defined system design exactly for that project, including shared tokens, CSS sources, typography, spacing, and component patterns.
- Follow the convention-defined component-spec structure exactly for that project, including section order, headings, table schema, field naming, and assumption format.
- Ensure every displayed element has a clear source basis or an explicit assumption.
- Ensure every displayed element also exists in the approved layout/component plan; treat missing-plan additions as scope changes, not implementation freedom.
- Convert business-spec wording into user-appropriate UI text instead of pasting requirement language directly into the screen, except for explicitly fixed messages.
- Use layout creativity to improve usability, hierarchy, and flow, not to introduce unsupported UI content.
- Prefer simple, readable screens over dense mockups with too much explanation.

## Default output patterns

Unless the user asks for a specific format, prefer one of these:

- Single-screen package: HTML wireframe + companion `.md` spec
- Screen update package: revised HTML + updated `.md` assumptions/spec
- State-split package: one base screen plus separate files for materially different states
- Modal package: parent screen + modal wireframe + navigation links
- Client-review package: snapshots + review Markdown + companion specs as needed

## Anti-patterns

- Starting layout work before understanding the business purpose of the screen
- Treating a wireframe like visual design instead of structural analysis
- Mixing assumptions, confirmed rules, and speculative UI without labels
- Hiding business behavior inside prose notes on the screen
- Using one file for multiple materially different states that should be separated
- Inventing unsupported data, CTAs, or calculations for visual completeness
- Adding text, buttons, sections, indicators, or helper content with no source or no real display value
- Adding new components or sections during implementation that were not part of the approved layout/component plan
- Copying raw specification language, AC wording, or business-rule sentences directly into the user-facing UI when the source did not require exact wording
- Breaking convention-defined folder, naming, or linking rules
- Ignoring the convention-defined system design and introducing a parallel visual language
- Writing component specs in a custom format when the convention already defines the required structure
- Losing traceability between HTML, component spec, assumptions, and source story
