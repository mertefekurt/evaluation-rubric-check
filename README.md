# evaluation-rubric-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check evaluation-rubric-check`. This repository is archived.

Check evaluation rubrics for vague criteria, weights, and examples.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `vague-criteria` | high | Criteria are vague | Make rubric criteria measurable |
| `missing-weights` | medium | Weights missing | Assign scoring weights |
| `missing-examples` | low | Examples missing | Add scoring examples |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/evaluation-rubric-check.git
cd evaluation-rubric-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
criteria vague weights missing examples none
```

```bash
evaluation-rubric-check examples/sample.txt
```

```text
# evaluation-rubric-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `vague-criteria` in `line:1`: criteria are vague
  - recommendation: make rubric criteria measurable
- **medium** `missing-weights` in `line:1`: weights missing
  - recommendation: assign scoring weights
- **low** `missing-examples` in `line:1`: examples missing
  - recommendation: add scoring examples
```

A record that passes every check looks like this:

```text
criteria groundedness weights 40 examples included
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/evaluation_rubric_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
