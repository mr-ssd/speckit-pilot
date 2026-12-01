# Feature Specification: Dry-Run Summary for ConfigWeaver

**Feature Branch**: `001-dry-run-summary`

**Created**: 2026-12-01

**Status**: Draft (awaiting clarification)

**Input**: SMIT-2, "Pilot sample: add a dry-run summary to ConfigWeaver", and the assessment comment on that issue (2026-11-30, issue-text-only; no `decision.md` exists). Operators of ConfigWeaver, a fictional configuration tool, need to tell at a glance what an apply operation would change before they authorize it. Today the dry-run command prints per-item details, which are hard to scan in a long run. Add a final summary with counts of additions, updates, removals, and unchanged items.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See what an apply would change (Priority: P1)

An operator runs a dry run before authorizing an apply and reads a final summary that states how many additions, updates, removals, and unchanged items are in the plan, without counting the itemized details by hand.

**Why this priority**: This is the need stated in the issue and delivers value on its own.

**Independent Test**: Run a dry run against a plan with a known mix of outcomes and compare the summary with the itemized plan.

**Acceptance Scenarios**:

1. **Given** a plan with additions, updates, removals, and unchanged items, **When** the operator runs a dry run with the summary shown, **Then** the output ends with a count for each of the four categories that matches the itemized plan.
2. **Given** a plan in which one change category has no items, **When** the summary is shown, **Then** that category appears with a count of zero.
3. **Given** a dry run with the summary shown, **When** it completes, **Then** the itemized details remain available for review and the target configuration is unchanged.

---

### User Story 2 - Recognize a no-op (Priority: P2)

An operator can tell immediately that an apply would change nothing, and does not confuse that result with a plan that contains changes.

**Why this priority**: The issue requires a no-op to be distinguishable from planned changes. It depends on the summary from User Story 1.

**Independent Test**: Run dry runs against an empty plan and an unchanged-only plan, then against a plan with one change.

**Acceptance Scenarios**:

1. **Given** an empty plan, **When** the summary is shown, **Then** all four counts are zero and the summary states that no changes are planned.
2. **Given** a plan containing only unchanged items, **When** the summary is shown, **Then** additions, updates, and removals are zero and the summary states that no changes are planned.
3. **Given** a plan with at least one addition, update, or removal, **When** the summary is shown, **Then** it does not state that no changes are planned.

---

### User Story 3 - Keep existing script consumers working (Priority: P3)

A person who maintains a script that reads dry-run output can upgrade ConfigWeaver without the script breaking.

**Why this priority**: The issue requires existing consumers to be identified and their contract preserved. Which consumers and formats are covered is open.

**Independent Test**: Compare the output of each supported consumer-facing mode before and after the feature, for the same plan.

**Acceptance Scenarios**:

1. **Given** an output mode that is a supported contract for scripts, **When** the same dry run is performed after the feature is delivered, without any new choice by the caller, **Then** that output keeps its agreed format.

### Edge Cases

- Empty plan: all counts are zero and the result is shown as a no-op.
- Unchanged-only plan: shown as a no-op.
- Removals only: shown as planned changes, not as a no-op.
- Long plan: the summary is the final part of the output, after the itemized details.
- Configuration values or secrets appear in itemized details: none of them appear in the summary.
- The counting of an item that covers several resources is open (see FR-008).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A dry run MUST be able to present a final summary with separate counts of additions, updates, removals, and unchanged items.
- **FR-002**: The summary MUST show all four categories, including those with a count of zero.
- **FR-003**: The summary counts MUST agree with the itemized plan produced by the same dry run.
- **FR-004**: The summary MUST state that no changes are planned when additions, updates, and removals are all zero, and MUST NOT state this otherwise.
- **FR-005**: The summary MUST contain only fixed descriptive text, category labels, and counts. It MUST NOT contain configuration values, secrets, or item identifiers.
- **FR-006**: A dry run MUST leave the target configuration untouched, whether or not the summary is shown.
- **FR-007**: The itemized details MUST remain available for review when the summary is shown.
- **FR-008**: Counts MUST use a defined counting unit and a defined source for unchanged items. [NEEDS CLARIFICATION: does the itemized plan include every unchanged item, and is one plan item or each resource it covers counted?]
- **FR-009**: Output that existing scripts depend on MUST keep its agreed format. [NEEDS CLARIFICATION: which output modes and streams do scripts consume, and is the current text format a supported contract?]
- **FR-010**: The way the summary is enabled MUST be defined for operators. [NEEDS CLARIFICATION: is the summary shown by default or only when the caller asks for it, and in which output modes?]

### Key Entities

- **Itemized plan**: The per-item description of what an apply would do, produced by a dry run.
- **Plan item**: One entry in the itemized plan, with an outcome such as addition, update, removal, or unchanged. Its relationship to resources is open (FR-008).
- **Dry-run summary**: The four category counts and the no-op statement derived from one itemized plan.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For mixed-change, empty, unchanged-only, and removals-only plans, 100% of summary counts match the itemized plan.
- **SC-002**: An operator can determine whether an apply would change anything, and how many items fall in each category, from the final summary alone.
- **SC-003**: Across all dry-run test cases, with and without the summary, the target configuration shows zero modifications.
- **SC-004**: Across test plans containing marked sample secrets and configuration values, none of them appear in the summary.
- **SC-005**: 100% of output modes agreed as supported script contracts keep their format for callers who make no new choice.

## Assumptions

- ConfigWeaver is fictional. The issue provides no sample output, usage data, or list of consumers, and the `speckit-pilot` repository contains no ConfigWeaver source code at the time of writing.
- The users are operators who review a dry run before authorizing an apply, and maintainers of scripts that read its output.
- Scope is limited to dry-run reporting and its validation. Changes to apply behavior, to how the plan is computed, and caller-side aggregation tooling are out of scope.
- Maintainer scope for SMIT-2 on 2026-12-01 is Planning only, stopping at Plan Approval, with no implementation, release, or deployment.
