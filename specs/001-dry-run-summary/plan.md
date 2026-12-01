# Implementation Plan: Dry-Run Summary for ConfigWeaver

**Branch**: `001-dry-run-summary` | **Date**: 2026-12-01 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-dry-run-summary/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Add an opt-in `--summary` flag to the ConfigWeaver dry run. When requested in text output, a counts-only block is appended to stdout after the itemized details. Without the flag, stdout, stderr, and exit status do not change.

The repository has no ConfigWeaver source code, so there is no existing output to preserve. The plan therefore delivers two ordered slices:

1. **Reference baseline**: a minimal dry run that reads a prepared plan file and prints itemized details, with its output frozen in golden files.
2. **Summary**: the requested feature, built on that baseline without changing the golden files.

Counting happens in the same single pass that prints the items, so counts and itemized output cannot come from different data ([research.md](./research.md), D5).

## Decisions for Plan Approval

The spec does not settle these. Each is recorded with alternatives in [research.md](./research.md).

| # | Decision | Why the maintainer should look |
|---|---|---|
| D1 | Build the reference baseline as part of this feature, in Python with the standard library only | The spec assumes an existing dry run and limits scope to reporting and validation. The baseline is **additional scope**, and "unchanged output" can only mean unchanged from this new baseline. |
| D2 | The summary is requested with `--summary`; off by default, no environment variable or configuration setting | New command interface |
| D3 | A requested summary goes to stdout, after the itemized details | Scripts that add `--summary` will see extra stdout lines |
| D4 | With a non-text output mode, the request is ignored silently: same output and exit status as without it | An operator gets no notice that no summary was produced |
| D10 | An interrupt, forced kill, or failed write to stdout produces no summary at all | FR-011 says a partial failure marks the summary incomplete; these cases cannot reliably print one |

## Technical Context

**Language/Version**: Python 3.12 or later (3.14.10 is installed where this plan was written)

**Primary Dependencies**: Runtime: none (standard library only). Development: `ruff` for linting and formatting, pinned with hashes in `requirements-dev.txt`

**Storage**: Reads one local plan file (JSON Lines); writes only to stdout and stderr

**Testing**: `unittest` (standard library); golden-file and subprocess tests

**Target Platform**: Linux command line

**Project Type**: Command-line tool

**Performance Goals**: None stated in the spec. The design is one pass over the plan with summary memory independent of plan length

**Constraints**: Dry run is read-only; no network access; summary holds only fixed text and counts; deterministic output

**Scale/Scope**: One command, one new flag, a few small modules. No real ConfigWeaver integration

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

The constitution (v0.1.0-draft) is **not ratified**; it is applied here as guidance. No conflict with it was found.

| Principle | How the plan complies | Before research | After design |
|---|---|---|---|
| I. Maintainer-Gated Change | Tracked as SMIT-2. Planning was authorized by the maintainer on 2026-12-01 and stops at Plan Approval | Pass | Pass |
| II. Spec Before Code | Spec is clarified; no code until the plan is approved; requirements are traced below and to tasks later | Pass | Pass |
| III. Quality and Testing | Tests for every acceptance scenario; deterministic local fixtures; lint, format, and full test commands in [quickstart.md](./quickstart.md); two reviewable slices | Pass | Pass |
| IV. Defensive Security | No secrets (synthetic markers only); one justified development dependency, pinned; input treated as untrusted; threat model assigned to the Security Engineer | Pass | Pass, threat model pending |
| V. CI-Owned Releases | No release or deployment. The repository has no CI workflow, so a checks-only workflow is proposed for DevOps review | Pass | Pass, DevOps review pending |

The maintainer's current scope for SMIT-2 is Planning only. This plan does not authorize implementation.

## Design

### Flow

```mermaid
flowchart LR
    F[plan file] --> R[plan source: validate one record at a time]
    R --> W[renderer: write item to stdout]
    W --> T[tally: count the written item]
    T --> R
    R -->|end marker or failure| G{summary requested and text output?}
    G -->|yes| S[append summary block]
    G -->|no| X[exit]
    S --> X
```

### Components

| Component | Responsibility | Slice |
|---|---|---|
| `plan_source.py` | Yield validated plan items from the file; raise a fixed, value-free error on any malformed or truncated input | Baseline |
| `render.py` | Print itemized lines and details | Baseline |
| `cli.py` | Arguments, the dry-run loop, error message, exit status | Baseline, then summary |
| `summary.py` | Tally counts, decide completeness, format the block, decide whether it applies | Summary |

`summary.py` receives only each item's outcome and a completion flag. It never receives identifiers or details, which enforces FR-005 by construction.

### Behaviour rules

- A summary is **complete** only if the source reached its end marker and every item has a recognized outcome.
- The no-op statement appears only on a complete summary with zero additions, updates, and removals.
- An item is counted only after all its itemized lines have been written.
- On failure, the existing error message and exit status are unaffected by `--summary`. The error is flushed to stderr first, then the incomplete summary is written to stdout.
- Unexpected errors print the same fixed message, never a traceback or input content.

The exact interface and text are in [contracts/cli-dry-run.md](./contracts/cli-dry-run.md); entities and states are in [data-model.md](./data-model.md).

### Design tradeoffs

- **stdout for the summary** keeps it the final part of the output the operator reads. The cost: a caller that opts in must tolerate the extra lines. Callers that do not opt in are unaffected.
- **Ignoring the request for non-text output** matches "no summary is added" without touching another mode's streams or exit status. The cost is no feedback to the caller.
- **A prepared plan file** keeps plan computation out of scope and makes partial failure reproducible without fault-injection hooks. The cost: nothing here proves behaviour against a real configuration target.
- **No per-reason or "other" count** keeps to the four categories. An incomplete summary does not say why it is incomplete; the itemized output and stderr do.

## Dependencies

| Dependency | Use | Justification |
|---|---|---|
| Python standard library | Runtime and tests | No installation or supply-chain surface |
| `ruff` (development only) | Lint and format check | Constitution III requires both and the standard library provides neither. The exact version and hashes are selected from PyPI at implementation |

No external services or integrations.

## Test Strategy

| Level | Covers | Requirements |
|---|---|---|
| Golden baseline | stdout, stderr, and exit status without `--summary` for every fixture, compared byte for byte; golden files are committed in the baseline slice and unchanged by the summary slice | FR-009, SC-005 |
| Additivity | For every fixture: stderr and exit status are identical with and without `--summary`, and stdout with it equals baseline stdout plus the summary block | FR-007, FR-009, FR-010 |
| Summary unit | Counts, zero categories, no-op, incomplete states, applicability by output mode | FR-001, FR-002, FR-004, FR-010, FR-011 |
| CLI end to end | Mixed, empty, unchanged-only, removals-only, multi-resource, long, unrecognized-outcome, truncated, malformed, and unreadable plans; expected counts are written by hand per fixture | FR-001–FR-004, FR-008, FR-011, SC-001, SC-002, SC-006 |
| Leakage | Marker values in identifiers and details never appear in the summary block; error messages contain no input content | FR-005, SC-004 |
| Read-only | An audit hook records no write, delete, or rename operations, and a temporary working directory is byte-identical afterwards, with and without `--summary` | FR-006, SC-003 |

**Limits of this evidence**:

- The reference dry run has no configuration target, so the read-only test shows that it modifies no files, not that a real target is safe.
- Only text output exists. The non-text rule is tested at the applicability function, not end to end (User Story 3, scenario 2).
- "Same as before" compares against the baseline defined here, not against a previously released tool.
- The contract is taken to cover dry-run output. Help and usage-error text will list the new flag.

## CI/CD and Infrastructure

Proposed for DevOps review: one GitHub Actions workflow running the lint, format, and test commands on pull requests, with read-only token permissions, actions pinned by commit SHA, and no secrets. No containers, Kubernetes, Ansible, or cloud resources; no release pipeline.

## Threat Model

*Placeholder: owned by the Security Engineer. Not yet assessed.*

- **Assets and trust boundaries**: _to be completed_
- **Threats** (for example: secret or value leakage; forged summary or no-op lines through plan content; a truncated plan read as a no-op; unintended writes; development and CI supply chain): _to be completed_
- **Mitigations and residual risk**: _to be completed_

## Project Structure

### Documentation (this feature)

```text
specs/001-dry-run-summary/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── cli-dry-run.md
├── checklists/
└── tasks.md             # created by /speckit-tasks
```

### Source Code (repository root)

None of these exist yet.

```text
configweaver/
├── __init__.py
├── __main__.py
├── cli.py
├── plan_source.py
├── render.py
└── summary.py
tests/
├── fixtures/            # plan files
├── golden/              # expected baseline streams and exit status
├── test_baseline.py
├── test_summary.py
├── test_cli_summary.py
└── test_safety.py
pyproject.toml           # lint and format settings
requirements-dev.txt     # pinned development dependency
.github/workflows/ci.yml # proposed, pending DevOps review
```

**Structure Decision**: A single flat package with no build or install step, run as `python3 -m configweaver`.

## Complexity Tracking

No constitution violations to justify.
