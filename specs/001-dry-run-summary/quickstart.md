# Quickstart: Validate the Dry-Run Summary

**Status**: Nothing is implemented. These commands describe how to validate the feature after implementation; none has been run.

## Prerequisites

- Python 3.12 or later, from the repository root
- Development dependency, in a virtual environment:

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install --require-hashes -r requirements-dev.txt
```

## Required checks

```bash
ruff check .
ruff format --check .
python3 -m unittest discover -s tests -v
```

Expected: all three exit `0`.

## End-to-end scenarios

Each uses a fixture in `tests/fixtures/`. Output rules are in the [CLI contract](./contracts/cli-dry-run.md).

```bash
python3 -m configweaver dry-run --plan tests/fixtures/<name>.jsonl --summary; echo "exit=$?"
```

| Fixture | Expected summary | Exit | Spec |
|---|---|---|---|
| `mixed` | Complete; counts match the itemized lines; no no-op statement | 0 | US1 |
| `removals_only` | Complete; no no-op statement | 0 | Edge cases |
| `empty` | Complete; all zero; no-op statement | 0 | US2.1 |
| `unchanged_only` | Complete; no-op statement | 0 | US2.2 |
| `multi_resource` | The item counts once | 0 | FR-008 |
| `unrecognized` | Incomplete; no no-op statement | 0 | US2.5 |
| `truncated` | Incomplete; no no-op statement; error on stderr | 1 | US2.4 |

## Existing-output compatibility

```bash
f=tests/fixtures/mixed.jsonl
d=$(mktemp -d)
python3 -m configweaver dry-run --plan "$f" >"$d/base.out" 2>"$d/base.err"; echo "exit=$?"
python3 -m configweaver dry-run --plan "$f" --summary >"$d/sum.out" 2>"$d/sum.err"; echo "exit=$?"
cmp "$d/base.err" "$d/sum.err"
head -c "$(wc -c <"$d/base.out")" "$d/sum.out" | cmp - "$d/base.out"
```

Expected: equal exit statuses and silent comparisons. The test suite also compares runs without `--summary` against `tests/golden/`, and `git log -- tests/golden` should show no change from the summary slice.

## Safety checks

Covered by the test suite: no marked secret or value in any summary block, and no file writes during a dry run. See the limits listed in the [plan](./plan.md#test-strategy).
