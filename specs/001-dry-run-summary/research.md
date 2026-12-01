# Research: Dry-Run Summary for ConfigWeaver

**Date**: 2026-12-01 | **Spec**: [spec.md](./spec.md)

Evidence base: the clarified spec, the constitution draft, and the repository contents (Spec Kit files, a README, and this feature's documents; no source code, tests, or CI workflow). ConfigWeaver is fictional, so these are design choices for maintainer approval, not findings about an existing product.

## D1. Baseline and stack

- **Decision**: Build a minimal reference dry run in Python (standard library only) that renders a prepared plan file. Freeze its output in golden files before adding the summary.
- **Rationale**: FR-003, FR-007, and FR-009 need an itemized output to agree with and preserve. Nothing exists to test against. Python needs no runtime dependencies or build step.
- **Alternatives considered**:
  - Design documents only, with no stack: tasks and acceptance criteria could not be tested.
  - Wait for real source: none is expected for a fictional tool.
  - Go or a shell script: Go adds a toolchain and build step with no benefit here; shell is weak at validating structured input.

## D2. How the summary is requested

- **Decision**: A boolean `--summary` flag on `dry-run`, off by default. Option abbreviations are disabled.
- **Rationale**: Explicit per invocation (FR-010); an unchanged command line behaves as before.
- **Alternatives considered**: Environment variable or configuration setting (can silently change output for existing scripts); separate summary command (a second run could see different data, against FR-003).

## D3. Stream for a requested summary

- **Decision**: stdout, as a block after the last itemized line.
- **Rationale**: The spec requires the summary to be the final part of the output. Order is guaranteed within one stream but not across two. Only callers who opt in see it.
- **Alternatives considered**: stderr (leaves stdout parsers unaffected even when opted in, but mixes a result with diagnostics and loses ordering); a separate file (adds a write path to a read-only command).

## D4. Summary requested with non-text output

- **Decision**: Ignore the request. Output, streams, and exit status are the same as without it. The reference tool implements only `text`; any other `--output` value is a usage error with or without `--summary`. One function decides whether the summary applies and returns false for any non-text mode.
- **Rationale**: Matches "no summary is added" (User Story 3, scenario 2) without inventing a machine-readable format.
- **Alternatives considered**: Reject the combination (the dry run would not happen); warn on stderr (more helpful to the operator, but changes another mode's streams); add a JSON mode (out of scope).

## D5. Keeping counts consistent

- **Decision**: One pass: read an item, write its itemized lines, then count it.
- **Rationale**: Counts describe exactly what was written (FR-003, FR-008, FR-011), including after a failure, with constant summary memory.
- **Alternatives considered**: Count before rendering or in a second pass (can disagree with output after a partial failure).

## D6. Plan input and partial failure

- **Decision**: JSON Lines, one plan item per line, closed by an end marker `{"end": true}`. Missing marker, content after it, a blank or malformed line, or a read error is a failed dry run.
- **Rationale**: Without a marker, a file cut at a line boundary would look complete and could be reported as a no-op. Streaming input makes a mid-run failure a plain fixture.
- **Alternatives considered**: One JSON document (a bad file fails before any item, so partial failure cannot be exercised naturally); JSON Lines without a marker (truncation undetectable); test-only failure flags (test behaviour in the product).

## D7. Recognized outcomes

- **Decision**: Exactly `add`, `update`, `remove`, `unchanged`, case-sensitive. Any other lowercase word (optionally hyphenated) is itemized as given, is not counted, makes the summary incomplete, and does not change the exit status.
- **Rationale**: FR-011 and the spec's replace, skip, and error examples.
- **Alternatives considered**: Treat unknown outcomes as failures (changes dry-run behaviour); add an "other" count (not in the spec).

## D8. Safe text handling

- **Decision**: Identifiers and details must be printable (no line breaks or control characters) and outcomes must be a single lowercase word (optionally hyphenated), otherwise the record is malformed. Errors name only the line number or a fixed reason.
- **Rationale**: Stops plan content from forging output lines such as a no-op statement, and keeps values out of errors.
- **Alternatives considered**: Escaping (more rules to specify and test); passing text through (forgeable).

## D9. Test and quality tooling

- **Decision**: `unittest`; `ruff` for lint and format, pinned with hashes.
- **Rationale**: One development dependency satisfies Constitution III.
- **Alternatives considered**: `pytest` (extra dependency not needed); separate linter and formatter (two dependencies); none (violates Constitution III).

## D10. Failures that cannot produce a summary

- **Decision**: Plan source errors and other catchable errors during the run produce the incomplete summary. An interrupt, a termination signal, a forced kill, or a failed write to stdout produces no summary.
- **Rationale**: No output can be guaranteed after a kill or a broken stream. Absence of a summary never states that no changes are planned.
- **Alternatives considered**: Best-effort summary from signal handlers (unreliable and harder to test).
