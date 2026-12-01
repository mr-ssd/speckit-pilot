# Feature Specification: Dry-Run Summary for ConfigWeaver

**Feature Branch**: `001-dry-run-summary`

**Created**: 2026-12-01

**Status**: Draft (clarified)

**Input**: SMIT-2, "Pilot sample: add a dry-run summary to ConfigWeaver", and the assessment comment on that issue (2026-11-30, issue-text-only; no `decision.md` exists). Operators of ConfigWeaver, a fictional configuration tool, need to tell at a glance what an apply operation would change before they authorize it. Today the dry-run command prints per-item details, which are hard to scan in a long run. Add a final summary with counts of additions, updates, removals, and unchanged items.

## Clarifications

### Session 2026-12-01

- Q: Which dry-run output do scripts rely on as a supported contract? → A: The current text output, including its streams (stdout/stderr).
- Q: Should the summary appear by default, or only when the caller asks for it, and in which output modes? → A: Only on request, in text output only.
- Q: Where does the unchanged count come from? → A: The itemized output lists every unchanged item.
- Q: If one plan item covers several resources, what is counted? → A: Plan items, so totals match the itemized output.
- Q: What should the summary show if the dry run fails partway, or an item is none of the four categories? → A: Mark the summary incomplete and never state that no changes are planned.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See what an apply would change (Priority: P1)

An operator runs a dry run before authorizing an apply, requests the summary, and reads a final summary that states how many additions, updates, removals, and unchanged items are in the plan, without counting the itemized details by hand.

**Why this priority**: This is the need stated in the issue and delivers value on its own.

**Independent Test**: Run a dry run against a plan with a known mix of outcomes and compare the summary with the itemized plan.

**Acceptance Scenarios**:

1. **Given** a plan with additions, updates, removals, and unchanged items, **When** the operator runs a text-output dry run and requests the summary, **Then** the output ends with a count for each of the four categories that matches the itemized plan.
2. **Given** a plan in which one change category has no items, **When** the summary is requested, **Then** that category appears with a count of zero.
3. **Given** a dry run with the summary requested, **When** it completes, **Then** the itemized details remain available for review and the target configuration is unchanged.

---

### User Story 2 - Recognize a no-op (Priority: P2)

An operator can tell immediately that an apply would change nothing, and does not confuse that result with a plan that contains changes.

**Why this priority**: The issue requires a no-op to be distinguishable from planned changes. It depends on the summary from User Story 1.

**Independent Test**: Run dry runs against an empty plan and an unchanged-only plan, then against a plan with one change.

**Acceptance Scenarios**:

1. **Given** an empty plan, **When** the summary is requested for a completed dry run, **Then** all four counts are zero and the summary states that no changes are planned.
2. **Given** a plan containing only unchanged items, **When** the summary is requested for a completed dry run, **Then** additions, updates, and removals are zero and the summary states that no changes are planned.
3. **Given** a plan with at least one addition, update, or removal, **When** the summary is requested, **Then** it does not state that no changes are planned.
4. **Given** a dry run that fails partway, **When** the summary was requested, **Then** the summary is marked incomplete and does not state that no changes are planned, even if no additions, updates, or removals were itemized.
5. **Given** a plan with an item that is none of the four categories, **When** the summary is requested, **Then** the summary is marked incomplete and does not state that no changes are planned.

---

### User Story 3 - Keep existing script consumers working (Priority: P3)

A person who maintains a script that reads dry-run output can upgrade ConfigWeaver without the script breaking.

**Why this priority**: The issue requires existing consumers to be identified and their contract preserved. The supported contract is the current text output, including its streams (stdout/stderr).

**Independent Test**: For the same plan, compare the text output and its streams before and after the feature without requesting the summary.

**Acceptance Scenarios**:

1. **Given** a text-output dry run, **When** it is performed after the feature is delivered without requesting the summary, **Then** the output and its streams (stdout/stderr) are the same as before, and no summary appears.
2. **Given** an output mode other than text, **When** a dry run is performed, **Then** no summary is added to that output.

### Edge Cases

- Empty plan from a completed dry run: all counts are zero and the summary states that no changes are planned.
- Unchanged-only plan from a completed dry run: the summary states that no changes are planned.
- Removals only: shown as planned changes, not as a no-op.
- Long plan: the summary is the final part of the output, after the itemized details.
- Configuration values or secrets appear in itemized details: none of them appear in the summary.
- One plan item covers several resources: it counts once.
- Dry run fails partway: a requested summary is marked incomplete and never states that no changes are planned.
- An item is none of the four categories (for example replace, skip, or error): the summary is marked incomplete and never states that no changes are planned.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A dry run MUST be able to present, on request, a final summary with separate counts of additions, updates, removals, and unchanged items.
- **FR-002**: The summary MUST show all four categories, including those with a count of zero.
- **FR-003**: The summary counts MUST agree with the itemized plan produced by the same dry run.
- **FR-004**: A complete summary MUST state that no changes are planned when additions, updates, and removals are all zero. The summary MUST NOT state this otherwise, including whenever it is incomplete.
- **FR-005**: The summary MUST contain only fixed descriptive text, category labels, and counts. It MUST NOT contain configuration values, secrets, or item identifiers.
- **FR-006**: A dry run MUST leave the target configuration untouched, whether or not the summary is shown.
- **FR-007**: The itemized details MUST remain available for review when the summary is shown.
- **FR-008**: Counts MUST count plan items, so that one item covering several resources counts once. The unchanged count MUST come from the itemized output, which lists every unchanged item.
- **FR-009**: The current text dry-run output, including its streams (stdout/stderr), is a supported contract for scripts and MUST keep its format when the summary is not requested.
- **FR-010**: The summary MUST appear only when the caller requests it, and only in text output.
- **FR-011**: A requested summary MUST be marked incomplete when the dry run fails partway or any item is none of the four categories. Its counts cover only the itemized items that fall in the four categories.

### Key Entities

- **Itemized plan**: The per-item description of what an apply would do, produced by a dry run and shown as the itemized output. It lists every unchanged item.
- **Plan item**: One entry in the itemized plan, with an outcome such as addition, update, removal, or unchanged. It may cover several resources and is counted once. An item with any other outcome makes the summary incomplete.
- **Dry-run summary**: The four category counts derived from one itemized plan, plus the no-op statement or incomplete marking where it applies. A summary is complete when the dry run finishes and every item is in one of the four categories; otherwise it is incomplete.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For mixed-change, empty, unchanged-only, and removals-only plans, 100% of summary counts match the itemized plan, counted by plan item.
- **SC-002**: From a complete summary alone, an operator can determine whether an apply would change anything and how many items fall in each category.
- **SC-003**: Across all dry-run test cases, with and without the summary, the target configuration shows zero modifications.
- **SC-004**: Across test plans containing marked sample secrets and configuration values, none of them appear in the summary.
- **SC-005**: Across all dry-run test cases without a summary request, 100% of text output keeps its format and streams (stdout/stderr).
- **SC-006**: Across test cases with a partial failure or an item outside the four categories, 100% of requested summaries are marked incomplete and none states that no changes are planned.

## Assumptions

- ConfigWeaver is fictional. The issue provides no sample output, usage data, or list of consumers, and the `speckit-pilot` repository contains no ConfigWeaver source code at the time of writing.
- The users are operators who review a dry run before authorizing an apply, and maintainers of scripts that read its output.
- Scope is limited to dry-run reporting and its validation. Changes to apply behavior, to how the plan is computed, caller-side aggregation tooling, and a summary in any output other than text are out of scope.
- Maintainer scope for SMIT-2 on 2026-12-01 is Planning only, stopping at Plan Approval, with no implementation, release, or deployment.
