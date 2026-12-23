# Output and exit codes

- [Introduction](#introduction)
- [Exit codes](#exit-codes)
- [JSON output](#json-output)
    - [Law and seals](#law-and-seals)
    - [Registers](#registers)
    - [When the check can't run](#when-the-check-cant-run)
- [Next steps](#next-steps)

## Introduction

By default, `check` prints lines for a person to read. If a script, a build or an AI agent runs it for you, use the exit code to decide what happens next and the `--json` option to find out why.

The examples on this page use the [VLRS](https://github.com/checkablelaw/vlrs) and [VCRS](https://github.com/checkablelaw/vcrs) repositories. Clone both to follow along.

## Exit codes

Every command ends with one of three codes:

| Code | Meaning |
|---|---|
| 0 | Everything that was checked passed |
| 1 | A check failed |
| 2 | `check` couldn't run or couldn't write its output, for example because a file is missing or an option is unknown |

Treat 1 and 2 differently. With code 1, read the output to see which check failed. With code 2, you have no usable result. This script tells the three codes apart. The `if` lets it read the code even under `set -e`, which would otherwise stop the script at the failed check:

```sh
citation=vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json
if check law "$citation" --cache vlrs/checker/cache > /dev/null; then
  code=0
else
  code=$?
fi

case $code in
  0) echo "the citation matches" ;;
  1) echo "the check failed" ;;
  *) echo "no usable result" ;;
esac
```

```text
the citation matches
```

> [!WARNING]
> `check law` also exits with 1 when it can't find the publisher's file. The citation may be fine. If the problem says `is not in the cache`, make sure the address it names is the publisher's, add `--fetch` and check again.

Code 0 covers what was checked. `check` can also report a line as skipped or not checked, such as a file that a seal names and you didn't pass. Those lines don't change the code, so [look for them in the output](checking-a-seal.md#checking-the-statement).

## JSON output

### Law and seals

With `--json`, `check law` and `check seal` print one JSON object on one line. Make a citation that fails, so there is something to see:

```sh
sed 's/361267/361266/' vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json > broken.json
check law broken.json --cache vlrs/checker/cache --json
```

This is the same object, laid out for reading, with the two passing lines left out:

```json
{
  "tool": "check 0.1.0",
  "kind": "a test vector",
  "passed": false,
  "failures": 1,
  "not_checkable": 0,
  "lines": [
    {
      "status": "fail",
      "label": "broken.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes",
      "problems": [
        "the span of sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3 is not sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b"
      ]
    }
  ]
}
```

Each entry in `lines` is one line of the normal output. If you have [jq](https://jqlang.org), you can print only the problems. A pipe ends with the exit code of `jq`, so take the code of `check` in a separate step, as above:

```sh
check law broken.json --cache vlrs/checker/cache --json | jq -r '.lines[] | select(.status == "fail") | .problems[]'
```

```text
the span of sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3 is not sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b
```

### Registers

A register gets an object of its own shape, with the counts, the coverage, the reasons and the grade of every record. To read the number of active records at each grade:

```sh
check register vcrs/templates/register.json --records=vcrs/templates/records.csv --json | jq -c '.counts'
```

```text
{"A":1,"B":2,"C":2,"D":2,"inactive":1}
```

These counts are per grade. The coverage in the normal output adds them up, so its "B or better" is A and B together.

### When the check can't run

If `check law` or `check seal` can't run, the JSON object holds an `error` and the exit code is 2:

```sh
check law missing.json --json
```

```text
{"error":"missing.json: No such file or directory (os error 2)"}
```

`check register` prints a plain line in that case, even with `--json`. Look at the exit code before you parse its output.

## Next steps

To run checks on every push, see [GitHub Actions](github-actions.md). To check a register from PHP, see [VCRS for PHP](vcrs-for-php.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0, `checkablelaw/vlrs` at commit `8bdc2ca` and `checkablelaw/vcrs` at commit `369e9ad`, on macOS, Apple silicon.
