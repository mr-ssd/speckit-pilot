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
| IV. Defensive Security | No secrets (synthetic markers only); one justified development dependency, pinned; input treated as untrusted; threat model assigned to the Security Engineer | Pass | Pass; threat model added, proposed changes P1–P8 open |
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

**Assessed**: 2026-12-01 by the Security Engineer against the plan, contract, data model, and tasks at commit `a2ee669`. Design review only: no code exists, so no mitigation is verified. Proposed changes (P1–P8) are **not applied** and need the maintainer's decision at Plan Approval.

### Assets

| Asset | Property to protect |
|---|---|
| A1. Dry-run result: counts, completeness, no-op statement, exit status | Integrity: an operator or script must not read "safe" from a run that is not |
| A2. Configuration values, secrets, and identifiers in plan content | Confidentiality |
| A3. Files on the operator's machine, including the plan file | Integrity: a dry run changes nothing |
| A4. Existing stdout, stderr, and exit status | Integrity of the script contract |
| A5. Developer machine and CI job | Integrity of dependencies, workflow, and token |

### Trust boundaries and data flows

| Boundary | Data crossing it | Trust |
|---|---|---|
| B1. Plan file → plan source | Bytes, which may be malformed, truncated, or crafted | Untrusted |
| B2. Command line → CLI | Plan path and options | Supplied by the caller; the tool runs with the caller's permissions |
| B3. CLI → stdout and stderr → terminal, script, or log | Identifiers and details (may be sensitive), counts, fixed errors | The reader relies on the structure of the output |
| B4. PyPI and GitHub Actions → developer machine and CI | `ruff`, `pip`, actions | Third party |
| B5. Pull request content → CI job | Code and tests that the job executes | Untrusted until reviewed |

The flow diagram under [Design](#design) covers B1 and B3. The tool has no network access, stored data, accounts, or elevated privileges.

**Assumption**: whoever can write the plan file controls what it says. The tool does not authenticate the plan or bind it to a later apply.

### Threats and mitigations

STRIDE: S spoofing, T tampering, R repudiation, I information disclosure, D denial of service, E elevation of privilege. Severity is the risk if the mitigation is missing.

| ID | STRIDE | Threat | Severity | Mitigation | Tasks | Status |
|---|---|---|---|---|---|---|
| TM-01 | I | A value, secret, or identifier appears in the summary | High | `summary.py` receives only outcomes and a completion flag; fixed text and counts | T015, T016 | Mapped |
| TM-02 | I | An error or traceback discloses input content or internals, including on an interrupt | Medium | Fixed stderr lines, no traceback, no chained exception text | T007, T009, T010; T021, T023 | Gap: interrupt and broken output (P3) |
| TM-03 | S, T | Plan content forges summary or no-op lines, or hides lines with control or bidirectional characters | High | Printable-only identifiers and details; single-word outcomes; whole-value validation; fixed line prefixes | T007, T008 | Gap: no rejection tests (P1); consumer rule unstated (P5) |
| TM-04 | T | A truncated plan is read as complete and reported as a no-op | High | End marker with nothing after it; completeness is false until the run finishes | T004, T007, T020, T022 | Mapped; strict marker type needs a test (P1) |
| TM-05 | T | Duplicate keys hide an earlier value: `outcome` `remove` then `unchanged` ends in a no-op statement | Medium | Reject duplicate keys in every JSON object as an invalid record | None | **Gap** (P2) |
| TM-06 | T, D | Invalid UTF-8, extreme nesting, or oversized numbers are silently altered, reported at the wrong line, or escape the fixed errors | Medium | Strict per-line UTF-8 decoding; every parser failure becomes the fixed invalid-record error | T007, T009 | **Gap** (P2) |
| TM-07 | T | An unrecognized, interrupted, or broken-output run is taken as safe | High | Only a whole summary block that ends in the no-op statement means a no-op; absence of a block means unknown; failed runs never exit `0` | T020–T023 | Gap: exit status undefined (P3); consumer rule unstated (P5) |
| TM-08 | T | A dry run writes, deletes, runs a process, or uses the network | High | Read-only access; audit-hook and byte-identity tests | T009, T015 | Gap: test scope (P4) |
| TM-09 | T | The summary changes output that existing scripts read | Medium | Opt-in flag, frozen golden files, additivity test, no abbreviations | T005, T006, T012, T025, T027 | Mapped |
| TM-10 | T, E | A compromised or substituted development dependency runs code | Medium | Exact version and hashes; `--require-hashes`; wheels only | T002, T028 | Gap: wheels only (P6) |
| TM-11 | E, I | A pull request misuses the CI token or runner | Medium | `pull_request` trigger; read-only token; actions pinned by SHA; no secrets; hosted runner; checkout credentials not persisted | T028 | Gap: trigger, runner, credentials (P6) |
| TM-12 | I | A real secret enters fixtures, golden files, or recorded test output | Medium | Synthetic markers only; secret scan of the change in Verification | T004, T030 | Mapped; scan is a Verification step |
| TM-13 | D | A very large file or line, or a path such as a pipe or device, hangs the run or exhausts memory | Low | One record at a time; no size limit | T007 | Accepted risk (R4) |

Repudiation: no threat identified; the tool records no actions and authorizes nothing.

### Proposed changes (not applied)

| ID | Change | Owning step | Threats | Analyze |
|---|---|---|---|---|
| P1 | Add fixtures and tests that each data-model rule rejects bad records: control, bidirectional, and line-separator characters; an outcome with a trailing newline, space, or capital; empty `id`; boolean or zero `resources`; unknown field; wrong types; `{"end": 1}` and a marker with extra keys. State that the outcome pattern must match the whole value (in Python, `re.match` with `$` accepts `"unchanged\n"`; use `fullmatch`) | tasks | TM-03, TM-04 | New |
| P2 | Define as invalid records: duplicate keys in any object (including the end marker), invalid UTF-8, and any other parse failure, including excessive nesting and oversized integers. Read bytes and decode each line strictly, so the line number is right and earlier items are still written. Add fixtures and tests | plan, then tasks | TM-05, TM-06 | U2, U3 |
| P3 | Contract: an interrupt exits `130` and a failed stdout write, including the final flush, exits `1`; neither exits `0`, prints a traceback, or appends a block after the failure; stderr is empty or one fixed line. A forced kill or termination signal keeps the operating-system status. Test with subprocesses | plan, then tasks | TM-02, TM-07 | U1 |
| P4 | Extend the audit check to open flags as well as mode (`os.open` reports no mode), permission, ownership, link, and timestamp changes, process creation, and network use | tasks (T015) | TM-08 | New |
| P5 | Contract, consumer rule: read the summary only as the final block, an empty line followed by `Summary:` at the start of a line, matching whole lines. Item text can contain summary-like words, so substring searches are unsafe. Require a whole block; treat a missing or partial one as unknown; never use exit status alone to approve an apply. Test that look-alike identifiers and details cannot produce that final block | plan, then tasks | TM-03, TM-07 | Relates to U5 |
| P6 | CI and install: `--only-binary :all:` with `--require-hashes`; `pull_request` only, never `pull_request_target`; GitHub-hosted runner; `persist-credentials: false` | plan, then tasks (T002, T028), with DevOps review | TM-10, TM-11 | Relates to U4 |
| P7 | If D10 is approved, narrow FR-011 and SC-006 and state that no summary means unknown, never no changes | clarify | TM-07 | I1 |
| P8 | Word SC-003 for the baseline as "a dry run creates, changes, or deletes no files", and run documented commands and subprocess tests without writing bytecode (`PYTHONDONTWRITEBYTECODE=1`) or state that interpreter caches are excluded | clarify and plan | TM-08 | C2 |

### Residual risk for maintainer acceptance

| ID | Risk |
|---|---|
| R1 | The plan file is not authenticated: a well-formed but wrong or edited plan, including one listing an identifier twice, gives a confident summary |
| R2 | Itemized output prints details, which may contain secrets, to the terminal and any log that captures it. This is baseline behaviour; only the summary is value-free |
| R3 | Exit `0` with an unrecognized outcome such as `error` (D7) can mislead a script that checks only exit status; a silently ignored request (D4) and D10 leave no summary |
| R4 | No input size limit (TM-13): availability of a local, caller-run command only |
| R5 | Printable look-alike characters are accepted in identifiers and details |
| R6 | Read-only evidence covers the reference tool's Python-level operations, not a real configuration target |

### Security acceptance criteria

To be checked in Verification. SAC-2 to SAC-5 and SAC-7 depend in part on the proposed changes.

| ID | Criterion | Threats | Depends on |
|---|---|---|---|
| SAC-1 | No marker, identifier, or detail appears in any summary block or error message | TM-01, TM-02 | Current tasks |
| SAC-2 | Every invalid-record class in P1 and P2 exits `1` with one fixed stderr line and never a complete summary | TM-03–TM-06 | P1, P2 |
| SAC-3 | No plan content produces a final summary block other than the tool's own | TM-03 | P5 for the test |
| SAC-4 | A truncated, failed, or unrecognized-outcome run never states that no changes are planned | TM-04, TM-07 | Current tasks |
| SAC-5 | Interrupted and broken-output runs exit nonzero without a traceback | TM-02, TM-07 | P3 |
| SAC-6 | Without `--summary`, output matches the frozen baseline | TM-09 | Current tasks |
| SAC-7 | A dry run performs no file change, process creation, or network use | TM-08 | P4 |
| SAC-8 | The development dependency installs only from hashed wheels; CI has a read-only token, SHA-pinned actions, no secrets, and no privileged trigger | TM-10, TM-11 | P6 |
| SAC-9 | Secret, dependency, and static-analysis scans of the implementation PR show no unresolved high or critical finding | TM-10, TM-12 | Verification |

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
