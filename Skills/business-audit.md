---
name: business-audit
description: Audit business-analysis outputs against source business documents to verify alignment, expose logic gaps, and propose precise corrections or additions. Use when Codex needs to review wireframes, specs, features, stories, acceptance criteria, or related BA outputs and check whether they still match the approved business intent.
---

# business-audit

Use this skill to audit BA outputs at a business-logic level: verify that outputs still match the approved source materials, identify missing or conflicting business logic, and recommend what should be corrected, clarified, or added.

## Workflow

1. Frame the audit assignment.
2. Choose the right source and convention path.
3. Compare outputs against the right business sources.
4. Make mismatches, logic gaps, impacts, and recommendations explicit.

## Step 1: Frame the assignment

Start every audit task by answering:

- What output is being audited: wireframe, feature spec, story spec, AC set, requirements pack, or another BA artifact?
- What approved business sources should this output be checked against: requirements, stories, AC, SRS, CRs, Q&A, or conventions?
- Is the audit focused on full alignment, one feature area, one screen, one flow, or one change request?
- What type of problem are we trying to catch: mismatch, omission, unsupported logic, conflicting rule, broken traceability, or scope drift?
- What artifact is actually needed now: audit findings, gap list, correction note, or remediation plan?

If the request is underspecified, make only the minimum assumptions needed to begin and state them clearly in the audit output.

## Step 2: Choose the path

Use convention-driven routing only:

- First find the active BA convention, workspace guide, or project source-of-truth that declares where source documents, approved outputs, templates, and related conventions live for this project.
- Follow the exact paths declared there. Treat those convention-defined paths as mandatory, even if older examples use another structure.
- Do not hard-code or assume a local folder for requirements, stories, specs, wireframes, or audit notes unless the convention maps work there.
- Route by artifact type using the convention-defined locations:
  - source business documents such as requirements, SRS sections, stories, AC, CRs, and approved clarifications
  - outputs under audit such as wireframes, feature specs, story specs, and review packages
  - conventions that define structure, naming, system design, or output rules
  - destinations for audit notes, remediation notes, or review summaries
- If the convention does not declare a needed path, raise the gap explicitly and use the nearest approved project source instead of inventing a new audit baseline.

## Step 3: Run the core business audit workflow

### 1. Establish the audit baseline

Before reviewing the output, identify:

- the approved source of truth
- the exact output version being audited
- the intended scope of the output
- the required business rules, flows, permissions, states, and validations
- the convention rules that also apply to this output

Do not audit against memory or assumptions when an approved source exists.

### 2. Compare source intent against delivered output

Review the output systematically against the source material:

- what business behavior is required
- what the output currently shows or states
- what is aligned
- what is missing
- what is added without source support
- what is contradictory or ambiguous

Every finding should tie the output back to a specific source statement, source artifact, or approved assumption.

### 3. Check business-logic completeness

Look specifically for logic gaps such as:

- missing states or alternate flows
- missing validation rules
- missing permissions or visibility conditions
- missing dependencies or preconditions
- conflicting wording between artifacts
- UI or spec behavior that the source does not support
- business rules that exist in one artifact but are absent in another dependent output

Do not stop at surface mismatch. Trace whether the gap creates downstream delivery, QA, design, or implementation risk.

### 4. Check traceability and consistency across artifacts

For any non-trivial audit, verify:

- source-to-feature consistency
- feature-to-story consistency
- story-to-AC consistency
- story/spec-to-wireframe consistency
- naming, scope, and rule consistency across related artifacts

If one artifact introduces meaning that upstream artifacts do not support, flag it explicitly.

### 5. Classify findings clearly

For each issue, make clear:

- what the issue is
- where it appears
- what source it conflicts with or fails to cover
- why it matters
- whether it is a mismatch, omission, unsupported addition, ambiguity, or convention violation

Separate confirmed issues from lower-confidence observations or open questions.

### 6. Recommend corrections, not just criticism

For each meaningful finding, recommend the next action:

- revise the output
- add missing business logic
- update the source artifact
- clarify the rule with stakeholders
- split the scope into multiple artifacts
- align downstream artifacts after an upstream correction

Recommendations should be specific enough that the team knows what to change and where to change it.

### 7. Escalate systemic gaps when needed

If the audit reveals a broader problem, call it out:

- missing business-source coverage
- repeated scope drift across artifacts
- broken artifact hierarchy
- inconsistent conventions
- outputs being created before upstream artifacts are stable enough

Do not treat a systemic issue like an isolated wording fix.

## Deliverable rules

- Make every audit output evidence-based, not impressionistic.
- Tie each finding to both an output location and a source basis.
- Separate confirmed mismatches from assumptions and open questions.
- Focus on business-logic correctness before editorial polish.
- Explain why each finding matters to delivery, QA, design, or stakeholder alignment.
- Provide concrete correction or remediation guidance.
- Follow project conventions for structure, naming, and output format exactly.

## Default output patterns

Unless the user asks for a specific format, prefer one of these:

- Audit findings list: issue, source basis, impacted output, recommendation
- Gap analysis note: missing logic, impact, proposed addition
- Output alignment review: what matches, what does not, what needs revision
- Remediation plan: ordered fixes across source and downstream artifacts
- Audit summary: major risks, major mismatches, next actions

## Anti-patterns

- Auditing against memory instead of the approved source documents
- Treating visual polish issues as more important than business-logic gaps
- Calling something wrong without citing the source basis
- Missing unsupported additions because the output “looks reasonable”
- Reviewing only one artifact when the real inconsistency is cross-artifact
- Mixing confirmed findings with guesses without labels
- Reporting vague problems without proposing a correction path
- Fixating on wording while missing missing states, rules, validations, or permissions
