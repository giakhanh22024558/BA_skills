# Wireframe - working convention

How to organize, name, structure, and review wireframe outputs. **Applies to every project** that uses the wireframe skill; a project may override specific locations, design-system sources, naming rules, or packaging rules in its active wireframe convention.

## Definition

A wireframe is a **low-fidelity structural representation of a screen, state, or modal** used to verify business flow, content hierarchy, interaction points, and screen-level logic before or during implementation.

This convention does **not** treat a wireframe as visual-polish output. Its purpose is to ensure that every wireframe:

- matches approved business documents
- stays aligned with the project system design
- avoids unsupported UI content
- is organized so later sessions can extend and review it safely

## Scope

This convention applies to:

- wireframe HTML files
- screen groups under the project wireframe area
- detail tabs that are split into separate files or folders
- pop-up or modal wireframes that must be reviewed independently
- child business screens under a parent feature or tab

## Core organization rules

The default organization model is:

- organize by feature first
- split by site when needed such as `admin`, `teacher`, `student`
- split major tabs into separate folders
- split child business screens into subfolders under the parent tab
- split each modal into its own file
- split each materially different business state into its own file

### Default example

```text
wireframes/
  admin/
    courses/
      general/
      module/
        assignment/
        quizz/
        folder/
      activity/
      document/
      session/
      member/
      progress/
      settings/
  teacher/
    courses/
  student/
    courses/
```

Do not mix unrelated sites or multiple materially different states in one reference file when the business logic is no longer the same.

### Child screens stay inside the parent tab folder

If one tab contains child flows or sub-domains, keep them under that tab's folder.

Example:

```text
admin/courses/module/
  assignment/
  quizz/
  folder/
```

Meaning:

- `module/assignment/` contains screens that come from the Module tab's assignment flow
- `module/quizz/` contains screens that come from the Module tab's quiz flow
- `module/folder/` contains screens that come from the Module tab's folder or file-management flow

## State splitting - when a separate file is required

Create a separate wireframe file when a different business state changes:

- available data
- available CTA actions
- visibility of sections or components
- empty-state behavior
- permission-driven access
- business readiness or availability conditions

### Typical examples

```text
student/portal/
  Student-Learning-Dashboard-Wireframe.html
  Student-Learning-Dashboard-No-Enrolled-Course-Wireframe.html
  Student-Learning-Dashboard-No-Upcoming-Session-Wireframe.html
  Student-Learning-Dashboard-Session-Not-Ready-Wireframe.html
```

Do not keep "has data" and "empty state", or "allowed action" and "not allowed action", inside one reference wireframe when those states produce materially different behavior.

## Modal handling convention

### Separate modal files

If a modal needs to be referenced, reviewed, or implemented as an independent UI state, split it into its own HTML file.

Do not rely on:

- `href="#modal-..."`
- `window.location.hash`
- inline-only custom JS

as the only way to represent the modal in the wireframe flow.

### Modal rendering rules

A split modal file should:

- preserve the original modal content and wording
- show the modal plus its dimmed backdrop
- avoid redrawing the full parent page if the background adds no review value

## File naming convention

Use clear business naming at the file level when the project convention does not declare another scheme.

### Main tab screens

Pattern:

```text
Admin-Course-<TabName>-Tab-Wireframe.html
```

Examples:

- `Admin-Course-Overview-Tab-Wireframe.html`
- `Admin-Course-Module-Tab-Wireframe.html`
- `Admin-Course-Document-Tab-Wireframe.html`

### Modal screens

Pattern:

```text
Admin-Course-<Context>-<Action>-Modal-Wireframe.html
```

Examples:

- `Admin-Course-Module-Activity-Select-Modal-Wireframe.html`
- `Admin-Course-Session-Create-Modal-Wireframe.html`
- `Admin-Course-Member-Enroll-Modal-Wireframe.html`

### Child business screens

Use domain-driven names that make the business purpose obvious.

Examples:

- `Admin-Assignment-Create-Wireframe.html`
- `Admin-Quiz-Detail-Wireframe.html`
- `Admin-Folder-Edit-Wireframe.html`
- `Admin-Document-Detail-Wireframe.html`

## Navigation convention

### Tab navigation

Main tabs should navigate by file, not by hidden panels inside one file.

### Parent return path

Child screens and modals should return to the correct parent tab screen for actions such as:

- Cancel
- Close
- Back

Do not leave return navigation ambiguous.

## Encoding rule

All wireframe HTML files and convention Markdown files must be saved in UTF-8.

Do not keep mojibake content such as broken Vietnamese strings in reference files. If a file is already broken, fix the source file that is actually being used for review or implementation.

## Working rules for future sessions

When creating or editing wireframes, follow this order:

1. Identify which tab, feature, state, or child flow the screen belongs to.
2. Audit the business flow and feature logic before drawing.
3. If you find conflict, missing logic, or ambiguity, raise it clearly before continuing.
4. For any component, metric, condition, or displayed value with business logic, verify that the current system actually supports the data, formula, state, and interaction.
5. For any value with logic, be able to answer:
   - where the value comes from
   - how it is calculated
   - what actions, states, or other flows affect it
6. Do not add unsupported components, information blocks, or logic-driven content.
7. If you want to propose a new component or logic that the current system does not support, raise it explicitly as a suggestion and explain:
   - what you want to add
   - what business or system logic would be required
   - which admin, teacher, or student flows would be affected
   - what risk appears if UI is drawn without real support behind it
8. Only add those changes after confirmation.
9. Place the file in the correct folder.
10. If it is a modal, split it into a `*Modal-Wireframe.html` file.
11. If it is a child screen under `module`, place it in the correct subfolder such as `assignment`, `quizz`, or `folder`.
12. Update all related `href` navigation links instead of editing only one file in isolation.
13. Recheck UTF-8 encoding before finishing.
14. If one screen has multiple materially different business states, split them into separate wireframe files.

## System design - mandatory alignment

Every new or updated wireframe must follow the **project-defined system design source**.

That includes, when declared by the project convention:

- shared CSS
- design tokens
- typography
- spacing
- component patterns
- popup and layout foundations

Do not create a parallel visual language inside an individual wireframe when the project already defines a shared system design.

### If the project uses a shared common area

Treat the shared common area as mandatory for:

- base CSS
- reusable component styles
- layout foundations
- shared visual tokens

If additional CSS is needed for a specific site or feature, it must extend the approved system design rather than redefine it.

When updating older wireframes, prefer moving repeated styling back into the shared system-design area so later design changes can propagate consistently.

## Content discipline - what may appear on the wireframe

Only show content that has real display value for the user and is supported by one of these:

- approved requirement or spec
- story or acceptance criteria
- SRS or approved business rule
- approved clarification
- convention-defined system-design structure
- explicit documented assumption

Do not add text, buttons, metrics, helper notes, or decorative elements just to make the screen feel richer.

### Minimalism rule

Prefer the smallest amount of on-screen content that still lets the user:

- understand context
- recognize the task
- complete the action
- interpret the system response correctly

Do not expose internal business explanations, hidden calculation notes, tenant notes, requirement references, or backlog references as visible UI copy unless the source explicitly says the user must see them.

Only show status, statistics, progress, reminders, warnings, classifications, or suggested next actions when the current system genuinely supports the logic needed to calculate and render them correctly.

## Chart and diagram convention for dashboard wireframes

Use charts or diagrams in dashboard wireframes only when they help the reviewer understand supported data faster than cards, tables, or progress lists already can.

### When chart usage is allowed

Charts may appear when:

- the screen is a dashboard, analytics area, progress view, or reporting-oriented summary screen
- the metric, state, or trend already exists in approved business sources
- the chart improves readability of the same supported information instead of inventing a new business story

Do not add a chart only to make the layout feel richer or more modern.

### Library preference

Use:

- `Chart.js` for simple wireframe visualization such as `line`, `bar`, `pie`, or `doughnut`
- `ECharts` only when the dashboard needs a more complex structure such as multiple series, multiple axes, or denser state visualization that would become awkward in `Chart.js`

Keep the implementation minimal. The library is only a presentation aid for the wireframe, not part of the business logic definition.

### Data and traceability rules

Every chart must stay grounded in approved business sources.

That means:

- each metric, label, legend item, series, and status grouping must have a source basis
- mock data should reflect the supported entities, states, or trends already present in the same screen or in the approved business documents
- the chart must not introduce new KPIs, derived states, or calculation logic that the current system does not define

If the team cannot explain where a chart value comes from or what business rule supports it, remove the chart or rewrite it as an explicit assumption.

### Layout and UI constraints

When a chart is used:

- place it inside a section with a clear business purpose
- use a short section title that helps the reviewer understand what the chart represents
- keep the surrounding layout minimal and do not add extra CTA groups, helper panels, or decorative blocks unless a source explicitly requires them
- do not let the chart hide the primary number, main status, or key label when the user still needs those values visible directly
- do not replace a simpler representation when a card, table, or list would communicate the supported information more clearly

### Technical wireframe constraints

When loading a chart library from CDN:

- keep the script usage short and readable
- do not let the chart library become a dependency for unrelated screen behavior
- ensure the layout still reads correctly if the chart fails to load
- verify UTF-8 safety for all Vietnamese text in chart labels, legends, tooltip text, and mock data literals

## Source traceability rule

Every meaningful screen element should be traceable to a source.

That includes:

- fields
- labels
- CTA buttons
- table columns
- tabs
- summary metrics
- warnings
- empty states
- visibility conditions

When reviewing a wireframe, the team should be able to answer:

- where this element comes from
- why it exists
- what rule or source supports it
- what other states or actions affect it

If that cannot be answered, the element should be removed, challenged, or rewritten as an explicit assumption.

## Editing completed wireframes

Do not silently modify completed historical wireframes.

If an older wireframe appears to need an update for flow, UI, or business alignment, raise:

- which file is affected
- why it needs to change
- what happens if it does not change

Only edit it after explicit confirmation.

## Review checklist

Before considering a wireframe cluster acceptable, verify:

1. The file is in the correct folder for its feature, site, tab, or child flow.
2. The filename clearly identifies the screen purpose.
3. Each modal that matters has its own file.
4. Each materially different business state has its own file.
5. Navigation links point to the correct related wireframe files.
6. The layout follows the project system design.
7. Every meaningful displayed element has a valid source basis or explicit assumption.
8. Unsupported logic, unsupported data, and unsupported CTA states are not shown.
9. The file encoding is valid UTF-8.
10. If a dashboard uses a chart or diagram, every metric, label, and series is traceable to an approved source.
11. If a dashboard uses a chart library, the fallback layout still remains readable when the chart does not load.

## Expected outcome

A wireframe cluster is acceptable under this convention when:

1. The folder structure makes it obvious which tab, flow, or state each file belongs to.
2. Important modals have their own reference files.
3. Core navigation can be understood without relying on hidden JS panel logic.
4. Filenames clearly distinguish tab screens, modals, and child business screens.
5. The active reference files contain no broken Vietnamese encoding.
6. Business logic has been reviewed before drawing starts.
7. The visible content stays minimal and action-oriented.
8. Every logic-driven component can be traced back to a source and a business reason.
9. Screens with materially different business states have separate files for review and implementation reference.
10. Charts or diagrams, when used, remain presentation-only and do not introduce unsupported business meaning.

## Anti-patterns

- Mixing multiple materially different business states into one reference file
- Keeping important modals inline-only with no independent wireframe file
- Using JS panel toggles as the main navigation model between major screens
- Adding unsupported labels, metrics, helper text, or CTA buttons
- Adding charts, diagrams, or dashboard metrics that have no approved business source
- Using a chart to imply new business logic, new KPIs, or new derived states that the specification never defined
- Showing logic-heavy values that the system does not actually support
- Ignoring the project system design and inventing a parallel style system
- Editing completed historical wireframes without explicit approval
- Leaving broken relative links after updating one file
- Saving wireframe or convention files in broken encoding

## Cross-references

- [foso-story-ac-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-story-ac-conventions.md) - Story and AC rules that often serve as source input for wireframe behavior
- [foso-epic-conventions.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/convention%20set-1/foso-epic-conventions.md) - project rules for Epic decomposition and Story grouping
- [diagram-wireframe.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/diagram-wireframe.md) - execution skill for producing wireframe outputs
- [business-audit.md](C:/Users/Admin/Desktop/Fos_edu/BA_skills/Skills/business-audit.md) - audit skill for checking whether wireframes still match business documents
