---
name: user-guide-writing
description: Write and refine end-user guides that are task-oriented, screen-aware, reusable, and aligned to project conventions and approved UI flows. Use when Codex needs to create, rewrite, structure, or complete user guide content from reference manuals, UIs, screenshots, wireframes, requirements, or business process notes.
---

# user-guide-writing

Use this skill to write user guides that help end users complete real tasks clearly, safely, and consistently across screens, roles, and business flows.

## Workflow

1. Frame the user-guide assignment.
2. Choose the right source and convention path.
3. Produce only the guide content needed for the target audience and scope.
4. Keep usability, clarity, and screen-to-action traceability explicit.

## Step 1: Frame the assignment

Start every user-guide task by answering:

- What product, portal, module, or business flow is this guide for?
- Which audience will use the guide: customer, admin, staff, vendor, driver, or another role?
- Is the request for a new guide, a rewrite, a template fill, or a section update?
- What does the user need to accomplish after reading the guide?
- What artifact is actually needed now: full guide, section pack, task-by-task guide, or a template-ready draft?

If the request is underspecified, make only the minimum assumptions needed to continue and record them explicitly.

## Step 2: Choose the path

Use convention-driven routing only:

- First find the active project convention that declares where user-guide templates, section structures, and source references live.
- Follow the exact paths declared there. Treat those convention-defined paths as mandatory, even if other examples use another structure.
- Do not hard-code or assume a local document format unless the convention maps work there.
- Route by artifact type using the convention-defined locations:
  - user-guide templates and required section order
  - approved screenshots, wireframes, UI references, or page names
  - requirements, SRS notes, process notes, or approved clarifications
  - output destinations for guide drafts or final files
- If the convention does not declare a needed path or format, raise the gap explicitly and use the nearest approved project source instead of inventing a new structure.

## Step 3: Run the core user-guide workflow

### 1. Understand the user task before writing

Do not start with headings alone. First identify:

- what the end user is trying to achieve
- what screen, page, module, or entry point they start from
- what prerequisites or permissions are required
- what sequence of actions they must take
- what visible result confirms success
- what limitations, warnings, or exceptions matter to that user

Every meaningful instruction should trace back to an approved screen, UI flow, process note, requirement, or business clarification.

### 2. Write from the end-user point of view

Write for the person performing the task, not for engineering or BA readers.

Prefer:

- direct action language
- explicit step-by-step flow
- visible labels the user can actually find on screen
- observable outcomes instead of implementation detail

Avoid:

- technical architecture detail
- backend terminology not visible to the user
- vague phrases such as "process the information accordingly"
- mixing several unrelated tasks into one section

### 3. Keep each section task-oriented

Each functional section should usually describe:

- one screen overview
- one user task
- one sub-flow
- or one closely related group of actions inside the same operating context

When a section grows too large, split it by:

- screen
- role
- action type
- or business sub-flow

Review each screen in a stable order:

- from left to right
- then from top to bottom

This keeps screen walkthroughs consistent and reduces the chance of skipping meaningful user-facing behavior.

### 4. Use the lightest structure that preserves usability

Most user-guide sections should clarify:

- purpose
- precondition when needed
- steps
- expected result
- notes or warnings when needed
- screen reference
- screen description

Do not add extra narrative when the user can understand the task from a concise action flow.

### 5. Make the wording concrete and observable

Use explicit action verbs such as:

- open
- select
- enter
- choose
- upload
- review
- confirm
- submit

Write what the user sees and does:

- button names
- menu names
- field labels
- status labels
- popup titles

Format visible UI labels consistently according to the project convention.

Focus only on components that matter for user guidance, such as:

- navigation
- actions
- validation
- status or state
- conditional visibility
- business logic
- meaningful displayed information

Do not describe every visible component on the screen if it has no functional, instructional, or decision-making value for the user.

### 6. Keep screenshots and screen descriptions meaningful

When screenshots or screen references are included:

- ensure they match the approved environment and current UI
- reference the exact screen or figure clearly
- describe only components that matter to the user task
- avoid describing generic layout elements unless they help the user orient themselves
- map each screenshot to the specific screen, sub-flow, or behavior block it actually supports
- place the screenshot immediately before the corresponding `Screen Description` or behavior-specific description block when the guide includes multiple images in one section
- avoid grouping unrelated screenshots together when they belong to different user actions or outcomes

Screen descriptions should explain business meaning and user purpose, not just repeat the label.

For globally consistent components such as header, footer, sidebar, or persistent navigation:

- describe them once in the most appropriate screen overview section
- skip repeating the same description in later sections unless their behavior changes by context
- only call them out again when the later screen uses them in a different way that matters to the user

### 7. Handle preconditions, results, and exceptions clearly

Add `Precondition` only when the task truly requires prior state such as:

- signed-in access
- existing data
- role permission
- prior completion of another task

Add `Expected Result` when the outcome should be visible or confirmed.

Add `Notes` or `Warning` when users need to know:

- a business limitation
- a validation rule
- a privacy or security reminder
- an exception case
- a conditional variation by role or state

### 8. Keep the guide reusable and maintainable

User-guide content should be easy to update when:

- screens change
- labels change
- new roles are added
- business flows split

To support maintainability:

- keep sections modular
- avoid repeating the same explanation in many places
- separate writing guidance from the reusable template
- keep assumptions, approved facts, and open questions distinct

Also assume that a component on one page may depend on configuration, data, or workflows owned by another module or screen.

Examples:

- a homepage promotion module may be configured from backend content management
- a product block may depend on category, pricing, stock, or campaign setup elsewhere
- a shortcut tile may route into another feature that has its own separate guide

Because of this, before drafting or finalizing a guide:

- review the list of related documents, modules, or feature guides that may affect the current screen
- suggest those related references to the user when they are likely needed for accurate writing
- or ask the user to choose which related documents should be treated as in scope before continuing

Do not silently assume a visible module is self-contained if its content, behavior, or availability may be controlled elsewhere.

When linking to local artifacts inside the user-guide deliverable set:

- prefer relative paths over absolute paths
- apply this rule to screenshots, attachments, related documents, exported files, and other local references
- use absolute paths only when a project-specific rule explicitly requires them for a different output surface

This keeps the guide portable across machines, folders, and review environments.

When writing the visible user-guide content itself:

- do not show raw technical file paths such as `screenshots/...`, local filesystem paths, temp paths, or artifact storage paths inside the HDSD body
- keep file-structure details out of end-user-facing wording unless the user explicitly asks for a technical artifact inventory
- when a screenshot or artifact is included, present it with a human-friendly screen reference, caption, or embedded asset rather than exposing its storage path in the visible prose

### 9. Verify and validate before finalizing

Check whether the guide content is:

- written for the correct audience
- aligned to the approved template
- screen-accurate
- easy to follow
- free of technical implementation noise
- scoped correctly
- consistent across similar sections

Call out ambiguity, missing screenshots, missing approvals, unclear labels, and user-flow gaps before finalizing.

## Deliverable rules

- Make every guide section task-oriented, not merely descriptive.
- Keep steps concise, explicit, and easy to follow.
- Write from the end-user perspective at all times.
- Follow the convention-defined template and section order exactly.
- Use only approved labels, flows, and screen references.
- Review screens from left to right, then top to bottom.
- Describe repeated global components only once unless their behavior changes materially.
- Include or call out cross-module references when a screen depends on configuration or behavior from another module.
- Prefer relative paths for local references inside the guide deliverable set.
- Do not expose raw artifact paths in the visible HDSD content.
- Prefer concise, structured instructions over long narrative explanation.

## Default output patterns

Unless the user asks for a specific format, prefer one of these:

- User guide draft: full sectioned draft aligned to the project template
- User guide rewrite: revised guide content with clearer task flow
- Section pack: a set of ready-to-insert guide sections for multiple screens
- Screen guide: one screen overview plus related user tasks
- Update note: revised sections only, with scope of change called out

## Anti-patterns

- Writing for system implementers instead of end users
- Mixing multiple unrelated tasks into one guide section
- Describing backend logic the user cannot see or act on
- Using vague actions with no visible UI reference
- Repeating the same explanation across many sections unnecessarily
- Describing every visible component even when it has no instructional value
- Treating a cross-module component as self-contained when its behavior is configured elsewhere
- Using absolute local paths for guide-internal references when relative paths would work
- Exposing raw screenshot or artifact paths in end-user-facing guide content
- Inventing sections outside the project template without approval
- Adding unsupported behavior that has no approved source
- Using screenshots or labels that do not match the current UI
