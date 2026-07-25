# Planning and prioritization convention

How to turn an approved business backlog into a delivery-ready planning view without mixing delivery metadata into the business scope.

## Purpose

Use this convention when work requires:

- a planning table derived from an approved backlog
- Feature or Story sequencing
- Sprint or release assignment
- priority review
- dependency and readiness review
- capacity-aware delivery recommendations

The business backlog remains the source of scope. The planning view records delivery decisions about that scope.

## Separation of concerns

### Business backlog

Use the business backlog to define:

- Epic, Feature, and Story scope
- actor and business outcome
- business rules and acceptance boundaries
- lifecycle of the business item

Do not use the backlog structure itself as proof of delivery order.

### Planning view

Use the planning view to define:

- priority and sequencing rationale
- dependencies and blockers
- readiness
- target Sprint or release
- estimates and capacity assumptions
- risks, constraints, and decisions

Keep planning metadata traceable to canonical backlog IDs. Do not duplicate or silently rewrite business scope in the planning file.

## Canonical planning table

Use one row per planned delivery item. Prefer Feature-level rows for roadmap or release planning and Story-level rows for Sprint planning.

| Column | Required | Rule |
|---|---|---|
| `Epic ID` | Yes | Canonical Epic identifier |
| `Feature ID` | Yes | Canonical Feature identifier |
| `Story ID` | Story planning only | Canonical Story identifier |
| `Item` | Yes | Short business-facing name |
| `Actor / beneficiary` | Yes | Primary actor or beneficiary |
| `Business outcome` | Yes | Observable value enabled by delivery |
| `Priority` | Yes | `Critical`, `Very high`, `High`, `Medium`, or `Low` |
| `Priority rationale` | Yes | Evidence supporting the assigned priority |
| `Dependencies` | Yes | Upstream IDs or `None` |
| `Dependency state` | Yes | `Clear`, `At risk`, or `Blocked` |
| `Readiness` | Yes | `Ready`, `Needs refinement`, or `Blocked` |
| `Status` | Yes | Current delivery status |
| `Lifecycle` | Yes | `Active`, `Inactive`, or `Deprecated` |
| `Target Sprint / release` | When scheduled | Approved delivery window |
| `BA estimate` | Optional | BA effort using the team's active scale |
| `Dev estimate` | Optional | Engineering estimate owned by the delivery team |
| `Risk / constraint` | When applicable | Material delivery or business risk |
| `Decision owner` | Yes | Owner who can approve priority or sequence |
| `Decision / review date` | Yes | Latest approved planning decision date |

Add project-specific columns only when they materially support a planning decision. Do not turn the table into a copy of every backlog field.

## Priority model

Assign priority from evidence, not intuition. Review each item in this order:

1. **Mandatory protection**: security, privacy, compliance, data integrity, contractual obligation, or production blocker.
2. **Dependency enablement**: foundation that unblocks several downstream capabilities.
3. **Minimum end-to-end value**: work needed to complete a usable business journey rather than isolated screens.
4. **Time criticality**: dated go-live, regulatory date, customer commitment, or expiring opportunity.
5. **Risk reduction and learning**: work that retires major uncertainty or validates a risky assumption early.
6. **Operational completeness**: administration, exception handling, supportability, and recovery required for sustainable use.
7. **Optimization and enhancement**: convenience, reporting depth, polish, or efficiency improvement after the core journey works.

### Priority definitions

| Priority | Use when |
|---|---|
| `Critical` | Delivery is blocked, unsafe, non-compliant, or unable to meet a committed release without the item |
| `Very high` | The item unlocks the critical path or completes the minimum end-to-end business journey |
| `High` | The item provides material value or operational completeness but does not independently block the critical path |
| `Medium` | The item improves usability, breadth, or efficiency after higher-order dependencies are satisfied |
| `Low` | The item is optional, deferrable, experimental, or primarily polish |

Do not assign `Critical` or `Very high` without a written rationale.

## Sequencing rules

Priority and sequence are related but not identical. Apply these rules:

1. Build prerequisite data, identity, permission, and platform capabilities before dependent business flows.
2. Prefer a thin end-to-end vertical slice over completing every administrative function first.
3. Sequence create or provision behavior before dependent view, transact, monitor, or report behavior when the latter cannot operate without data.
4. Deliver the smallest coherent path for one actor before duplicating the same capability across every actor.
5. Place risky integration, migration, performance, or security assumptions early enough to generate evidence.
6. Keep blocked items out of committed Sprint capacity until the blocking dependency has an owner and credible resolution.
7. Do not schedule deprecated or inactive items unless an approved reactivation decision exists.
8. Reserve capacity for defects, stabilization, and release readiness instead of filling all capacity with new scope.

## Tie-breakers within the same priority

When two items have the same priority, order them by:

1. unblocks more downstream work
2. completes an end-to-end journey
3. has greater time criticality
4. reduces greater business or delivery risk
5. is more ready for implementation
6. fits available capacity with less context switching
7. has the earlier approved commitment date

If the order is still uncertain, keep the items tied and request a decision from the named owner. Do not invent false precision.

## Optional comparative score

Use a score only when the team needs comparison across many similarly qualified items.

```text
Comparative score =
  (Business value + Time criticality + Risk reduction + Dependency enablement)
  / Job size
```

Use one consistent scale, such as `1` to `5`, for every numerator factor and a positive estimate for job size.

The score is decision support, not an automatic answer:

- mandatory protection can override the score
- blocked or unready work cannot become Sprint-ready because of a high score
- record the evidence behind each input
- do not compare scores created with different scales or estimation methods

## Readiness gate

An item may enter a committed Sprint only when:

- its business outcome and actor are clear
- scope and acceptance boundary are reviewable
- material dependencies are clear
- required UX, data, API, environment, and permission inputs are available or explicitly planned
- the delivery team owns the estimate
- no unresolved blocker makes completion implausible

Use `Needs refinement` when the item is valuable but not yet ready. Use `Blocked` when progress depends on an unresolved external condition.

## Planning workflow

1. Load the approved backlog and active Epic, Feature, and Story conventions.
2. Select Feature-level or Story-level planning based on the decision horizon.
3. Remove deprecated and inactive items unless explicitly under review.
4. Map dependencies and identify the critical path.
5. Apply the priority model and record rationale.
6. Apply sequencing rules and tie-breakers.
7. Check readiness and capacity.
8. Propose Sprint or release placement.
9. Obtain approval from the decision owner.
10. Record the decision date and keep changes traceable.

## Example

| Epic ID | Feature ID | Item | Business outcome | Priority | Dependencies | Readiness | Target Sprint | Priority rationale |
|---|---|---|---|---|---|---|---|---|
| `EPIC-01` | `FEAT-002` | Create course | Admin can establish the course used by downstream content and enrollment flows | Very high | Identity and permission baseline | Ready | Sprint 1 | Unlocks module, activity, enrollment, and learner access |
| `EPIC-01` | `FEAT-005` | Create module | Admin can structure course content | Very high | `FEAT-002` | Ready | Sprint 1 | Required for the minimum authoring-to-learning path |
| `EPIC-06` | `FEAT-XXX` | Consume learning content | Learner can complete the core learning journey | Very high | Course, module, enrollment | Needs refinement | Sprint 2 | Completes the first end-to-end user-value slice |
| `EPIC-01` | `FEAT-001` | Sort course list | Admin can reorder visible courses | Medium | Course list | Ready | Later | Convenience improvement that does not block the core journey |

## Review checklist

Verify that:

1. Every row maps to a canonical backlog item.
2. Priority has evidence and a decision owner.
3. Dependencies are explicit and directionally correct.
4. Sequence respects the critical path and end-to-end value.
5. Blocked or unready work is not presented as committed.
6. Estimates come from the responsible team.
7. Sprint assignment respects capacity and stabilization needs.
8. Business scope has not been silently changed in the planning view.
9. Deprecated and inactive items are handled explicitly.
10. The latest decision and review date are visible.

## Anti-patterns

- Sorting by Feature or Story ID and treating that as delivery order
- Prioritizing an item only because a senior stakeholder requested it
- Scheduling every screen for one role before completing an end-to-end journey
- Marking all go-live items `Critical`
- Using wireframe completion or specification length as proof of priority
- Ignoring dependencies because an item is small
- Committing blocked work to a Sprint
- Treating a calculated score as a substitute for judgment
- Letting BA estimates replace engineering estimates
- Mixing release-management tasks into the canonical business backlog

## Cross-references

- [foso-epic-conventions.md](foso-epic-conventions.md) - Epic scope and decomposition
- [foso-feature-spec-conventions.md](foso-feature-spec-conventions.md) - Feature specification
- [foso-story-ac-conventions.md](foso-story-ac-conventions.md) - Story slicing and acceptance criteria
- [agile.md](../Skills/agile.md) - backlog-definition execution workflow
- [ba-professional.md](../Skills/ba-professional.md) - BA planning and governance workflow
