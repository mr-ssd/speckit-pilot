---
description: "Task list for the ConfigWeaver dry-run summary"
---

# Tasks: Dry-Run Summary for ConfigWeaver

**Input**: Design documents from `/specs/001-dry-run-summary/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/cli-dry-run.md](./contracts/cli-dry-run.md), [quickstart.md](./quickstart.md)

**Tests**: Required by Constitution III and the plan's test strategy. In each phase, write the tests first and confirm they fail before implementing, except where a task says a test guards behaviour that already exists.

**Authorization**: Not approved for implementation. Plan Approval must come first, and the maintainer's current scope for SMIT-2 is Planning only.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel with the other [P] tasks in the same group (different files, no unfinished dependency)
- **[Story]**: User story from spec.md

## Phase 1: Setup (Shared Infrastructure)

- [ ] T001 [P] Create the empty package file `configweaver/__init__.py` and a `.gitignore` that excludes `.venv/`, `__pycache__/`, and `.ruff_cache/`
- [ ] T002 [P] Create `requirements-dev.txt` pinning an exact `ruff` version with hashes taken from PyPI, and no other direct dependency (plan, Dependencies)
- [ ] T003 [P] Create `pyproject.toml` with `ruff` lint and format settings only (no build system): target Python 3.12, and exclude the Spec Kit tool directories `.specify/` and `.claude/`

---

## Phase 2: Foundational (Reference Baseline Slice)

**Purpose**: Deliver the baseline dry run and freeze its output (research D1). Covers FR-006 and FR-009 groundwork. There is no `--summary` flag in this phase.

**⚠️ CRITICAL**: No user story work starts until T012 is complete.

- [ ] T004 Create fixtures in `tests/fixtures/`, using only synthetic values that do not resemble real credentials: `mixed.jsonl` (all four recognized outcomes with different counts, a multi-resource item, detail lines), `removals_only.jsonl`, `empty.jsonl` (end marker only), `unchanged_only.jsonl`, `multi_resource.jsonl`, `long.jsonl` (1,000 items across all four outcomes), `unrecognized.jsonl` (`replace`, `skip`, and `error` alongside unchanged items), `truncated.jsonl` (items, no end marker), `zero_bytes.jsonl`, `malformed.jsonl` (valid items, then a broken line), `after_end.jsonl` (content after the end marker), `secrets.jsonl` (distinct marker strings in identifiers and details). Format: `specs/001-dry-run-summary/contracts/cli-dry-run.md`, Plan file
- [ ] T005 Hand-write the expected `<name>.out`, `<name>.err`, and `<name>.exit` in `tests/golden/` for every fixture from T004, plus a `missing` case for a nonexistent plan path, from the Baseline output section of `specs/001-dry-run-summary/contracts/cli-dry-run.md`; do not generate them from program output
- [ ] T006 Write `tests/test_baseline.py`: run `python3 -m configweaver dry-run --plan <fixture>` as a subprocess for each golden case, with and without `--output text`, and compare stdout, stderr (as bytes), and exit status; also assert that `--output json` and the abbreviation `--pla` exit `2` with empty stdout. Confirm the tests fail
- [ ] T007 [P] Implement `configweaver/plan_source.py`: a generator that yields one validated plan item per line and returns normally only after a valid end marker with nothing after it. Validate `data-model.md` fields `Plan item.id`, `Plan item.outcome`, `Plan item.resources`, and `Plan item.details`, its unknown-field and wrong-type rule, and the end marker under Itemized plan (the sole key `end` with boolean `true`). Raise one exception type whose message is one of the contract's fixed stderr reasons and never contains input content
- [ ] T008 [P] Implement `configweaver/render.py`: write one item's itemized line, resource suffix, and detail lines to a given text stream exactly as in the Baseline output section of `specs/001-dry-run-summary/contracts/cli-dry-run.md`
- [ ] T009 Implement `configweaver/cli.py` and `configweaver/__main__.py` (depends on T007, T008): `main(argv)` returns the exit status; `dry-run` subcommand with `--plan` and `--output` (only `text`); abbreviations disabled on the parser and the subparser; UTF-8 output with `\n` line endings; read-only access to the plan file; for plan-source and unexpected errors print the single fixed stderr line, with no traceback, and return `1`
- [ ] T010 Add a test to `tests/test_baseline.py` that forces an unexpected exception containing a marker string during rendering and asserts the fixed `unexpected error` line, exit `1`, and no marker or traceback on stderr; fix `configweaver/cli.py` if needed
- [ ] T011 Run `ruff check .`, `ruff format --check .`, and `python3 -m unittest discover -s tests -v`; all must exit `0`
- [ ] T012 Commit the baseline slice (T001–T011) on its own, before any summary code, and note that commit's SHA for T027; `tests/golden/` must not change after this commit

**Checkpoint**: Baseline behaviour is frozen and tested.

---

## Phase 3: User Story 1 - See what an apply would change (Priority: P1)

**Goal**: A requested summary reports the four counts after the itemized details.

**Independent Test**: Run the `mixed` fixture with `--summary` and compare the counts with the itemized lines.

**Note**: Do not release this phase without Phase 4. Until then a no-op is not stated and incomplete runs get no summary.

### Tests for User Story 1

- [ ] T013 [P] [US1] Write unit tests in `tests/test_summary.py` for tallying all four categories, zero categories, category order, counting a multi-resource item once, and the exact complete block with changes from the contract; confirm they fail
- [ ] T014 [P] [US1] Write end-to-end tests in `tests/test_cli_summary.py` for `mixed`, `removals_only`, `multi_resource`, and `long` with `--summary`: hand-written expected counts, stdout equal to the golden stdout followed by the block, empty stderr, exit `0` (FR-001, FR-002, FR-003, FR-007, FR-008, SC-001); also assert `--summ` exits `2`; confirm they fail
- [ ] T015 [P] [US1] Write `tests/test_safety.py`: with `secrets` and `mixed`, assert no marker, identifier, or detail value appears in the summary block (FR-005, SC-004); then, calling `main` in-process with bytecode writing disabled, use an audit hook to assert no write-mode open, delete, rename, truncate, or directory creation or removal occurs, and that a temporary working directory holding a copy of the plan is byte-identical afterwards, with and without `--summary`, for every golden case (FR-006, SC-003). The read-only assertions guard existing behaviour and may pass for runs without `--summary`

### Implementation for User Story 1

- [ ] T016 [US1] Implement `configweaver/summary.py`: a tally that receives only outcomes, holding `data-model.md` fields `Dry-run summary.additions`, `Dry-run summary.updates`, `Dry-run summary.removals`, and `Dry-run summary.unchanged`; formatting of the complete block per the contract; and one applicability function that is true only when the summary was requested and the output mode is `text` (research D4)
- [ ] T017 [US1] Add `--summary` to `configweaver/cli.py` (depends on T016): count each item only after all its lines are written, and append the block after a run that finishes with only recognized outcomes
- [ ] T018 [US1] Run the three required checks from T011 and record the results

**Checkpoint**: Complete summaries with correct counts work.

---

## Phase 4: User Story 2 - Recognize a no-op (Priority: P2)

**Goal**: A no-op is stated only when it is certain; anything else is marked incomplete.

**Independent Test**: Run `empty`, `unchanged_only`, `mixed`, `unrecognized`, and `truncated` with `--summary`.

### Tests for User Story 2

- [ ] T019 [P] [US2] Add unit tests to `tests/test_summary.py` for the no-change and incomplete blocks, every combination of finished run, unrecognized outcome, and zero or nonzero changes, and that `No changes are planned.` appears only for a complete summary with no changes; confirm they fail
- [ ] T020 [P] [US2] Add end-to-end tests to `tests/test_cli_summary.py`: `empty` and `unchanged_only` state no changes; `mixed` and `removals_only` do not; `unrecognized` (exit `0`), `truncated`, `zero_bytes`, `malformed`, `after_end`, and `missing` (exit `1`) are incomplete without the statement, with hand-written counts and golden stderr (FR-004, FR-011, SC-002, SC-006); confirm they fail
- [ ] T021 [US2] Add tests to `tests/test_cli_summary.py` for research D10 and the plan's behaviour rules: an unexpected error produces an incomplete block that counts only fully written items; the stderr line is flushed before the block is written; a raised `KeyboardInterrupt` and a failing stdout write produce no block. Assert nothing about exit status or stderr for the last two, which the contract does not define. Confirm they fail where behaviour is new

### Implementation for User Story 2

- [ ] T022 [US2] Extend `configweaver/summary.py` with `data-model.md` fields `Dry-run summary.has_unrecognized` and `Dry-run summary.run_finished`, the derived `complete` and `no_changes` values, and the no-change and incomplete blocks
- [ ] T023 [US2] Update `configweaver/cli.py` (depends on T022): on plan-source or unexpected errors, write and flush the stderr line, then append the incomplete block when it applies; skip the block after an interrupt or a failed stdout write; keep exit statuses unchanged by `--summary`
- [ ] T024 [US2] Run the three required checks from T011 and record the results

**Checkpoint**: Every catchable outcome yields a correct summary state.

---

## Phase 5: User Story 3 - Keep existing script consumers working (Priority: P3)

**Goal**: Show that callers who do not request the summary see no change.

**Independent Test**: Compare each golden case with and without `--summary`.

These tests guard behaviour built in earlier phases, so they are expected to pass when written. Fix the source file if one fails; never edit `tests/golden/`.

- [ ] T025 [P] [US3] Add an additivity test to `tests/test_cli_summary.py` over every golden case: without `--summary`, output matches golden and contains no `Summary:` block; with it, stderr and exit status are identical and stdout is the golden stdout followed by exactly one block; usage errors with `--summary` have empty stdout and exit `2` (FR-009, FR-010, SC-005)
- [ ] T026 [P] [US3] Add unit tests to `tests/test_summary.py` showing the applicability function returns false when not requested and for non-text mode values such as `json`, with and without a request (User Story 3, scenario 2; function level only)
- [ ] T027 [US3] Confirm `git diff <T012 commit SHA> -- tests/golden` is empty, run the three required checks from T011, and record the results

**Checkpoint**: All three stories are verified.

---

## Phase 6: Polish and Cross-Cutting Concerns

- [ ] T028 [P] Add `.github/workflows/ci.yml` as reviewed by the DevOps Engineer: run on pull requests, `permissions: contents: read`, actions pinned by commit SHA, no secrets, a Python version satisfying 3.12 or later (chosen in DevOps review), install with `pip install --require-hashes -r requirements-dev.txt`, then the three required checks (plan, CI/CD and Infrastructure)
- [ ] T029 [P] Run every scenario in `specs/001-dry-run-summary/quickstart.md` and update its Status line and any command that differs from the delivered behaviour
- [ ] T030 Record the exact commands and local results in the draft PR description, report CI results separately, state the evidence limits from `specs/001-dry-run-summary/plan.md`, and keep the PR as a draft
- [ ] T031 [P] Add to `README.md` how to run the dry run and `--summary` (linking the contract), the required checks, and the rollback steps from `specs/001-dry-run-summary/plan.md`, CI/CD and Infrastructure (callers stop passing `--summary`, then revert the summary commits). Do this before T030

---

## Dependencies and Execution Order

```mermaid
flowchart LR
    S[Phase 1 Setup] --> F[Phase 2 Baseline]
    F --> U1[Phase 3 US1]
    U1 --> U2[Phase 4 US2]
    U2 --> U3[Phase 5 US3]
    U3 --> P[Phase 6 Polish]
```

- Phases run in order. US2 builds on US1's summary module, and US3 verifies the finished behaviour.
- Phase 2: T004 → T005 → T006, then T007 and T008, then T009 → T012.
- T002 must finish before the first lint run (T011).
- Within a story: tests, then `summary.py`, then `cli.py`, then checks.

### Parallel Examples

| Group | Tasks |
|---|---|
| Setup | T001, T002, T003 |
| Baseline modules | T007, T008 |
| US1 tests | T013, T014, T015 |
| US2 tests | T019, T020 (T021 edits the same file as T020, so it follows) |
| US3 tests | T025, T026 |
| Polish | T028, T029, T031 |

## Implementation Strategy

1. **Setup and baseline** (T001–T012): validate and commit.
2. **MVP is US1 plus US2** (T013–T024): US1 alone cannot state a no-op or mark incomplete runs.
3. **Compatibility** (T025–T027).
4. **Polish** (T028–T030).

Run each `/speckit-implement` stage as one phase, and record checks per phase. No task merges, releases, or deploys.
