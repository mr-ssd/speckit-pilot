# Contract: `configweaver dry-run`

Defines the reference baseline (the script contract, FR-009) and the opt-in summary. All output is UTF-8 with `\n` line endings.

## Invocation

```text
python3 -m configweaver dry-run --plan PATH [--output text] [--summary]
```

| Argument | Meaning |
|---|---|
| `--plan PATH` | Plan file to read (required) |
| `--output text` | Output mode; `text` is the default and only mode |
| `--summary` | Append the summary (text output only). New in the summary slice |

## Plan file

JSON Lines. Field rules are in [data-model.md](../data-model.md).

```text
{"id": "web/server", "outcome": "update", "resources": 3, "details": ["port: 80 -> 8080"]}
{"id": "db/user", "outcome": "unchanged"}
{"end": true}
```

## Baseline output (frozen)

**stdout**, per item in file order:

```text
<outcome> <id>
<outcome> <id> (<N> resources)      # when resources > 1
    <detail>                        # four spaces, one line per detail
```

Comments after `#` are explanatory and are not printed. A completed dry run with no items prints nothing.

**stderr** on failure, exactly one line:

```text
error: dry run failed: cannot read plan file
error: dry run failed: invalid record at line <N>
error: dry run failed: plan ended before the end marker
error: dry run failed: unexpected error
```

Content after the end marker is reported as an invalid record at its line.

**Exit status**: `0` completed (including unrecognized outcomes); `1` dry run failed; `2` usage error. Items written before a failure stay on stdout.

## Summary block

Appended to stdout only when `--summary` is given and the output mode is `text`. It starts with one empty line, and nothing follows it on stdout.

Complete, with changes:

```text

Summary: complete
  additions: 1
  updates: 2
  removals: 0
  unchanged: 3
```

Complete, no changes (the last line is added):

```text

Summary: complete
  additions: 0
  updates: 0
  removals: 0
  unchanged: 3
No changes are planned.
```

Incomplete:

```text

Summary: INCOMPLETE (counts do not cover the whole plan)
  additions: 0
  updates: 0
  removals: 0
  unchanged: 1
```

Rules:

- All four categories always appear, in this order, as decimal integers.
- `No changes are planned.` appears only in the complete no-change form. An incomplete block never contains it.
- The block contains only the fixed text above and the counts.

## Compatibility

- Without `--summary`: stdout, stderr, and exit status match the frozen baseline byte for byte.
- With `--summary`: stderr and exit status are unchanged; stdout is the baseline stdout followed by the block. Usage errors (status `2`) and interrupted or broken-output runs have no block.
- Help and usage-error text are outside the frozen contract and will list `--summary`.
- A non-text output mode never receives a block. Today any such value is a usage error.
