# Output and exit codes

- [Introduction](#introduction)
- [Exit codes](#exit-codes)
- [JSON output](#json-output)
    - [Law and seals](#law-and-seals)
    - [Reading a citation result](#reading-a-citation-result)
    - [Registers](#registers)
    - [When the check can't run](#when-the-check-cant-run)
- [Next steps](#next-steps)

## Introduction

By default, `check` prints lines for a person to read. If a script, a build or an AI agent runs it for you, use the exit code to decide what happens next and the `--json` option to find out why.

The examples on this page use the repositories of the [Verified Legal Reference Standard](https://github.com/checkablelaw/vlrs) (VLRS) and the [Verified Claimant Register Standard](https://github.com/checkablelaw/vcrs) (VCRS). Clone both to follow along.

## Exit codes

CLI 0.2.0 uses codes 0, 1 and 2. CLI 0.3.0 also uses 3 for `check law --source`:

| Code | Meaning |
|---|---|
| 0 | Everything that was checked passed |
| 1 | A check failed or the evidence contradicts a claim, even if another claim lacks evidence |
| 2 | `check` couldn't run or couldn't write its output, for example because a file is missing or an option is unknown |
| 3 | With `--source`, at least one check lacks evidence and none failed or found a contradiction |

With code 1 or 3, read the individual results. With code 2, you have no usable result. This example checks a vector without a Source, so only the first three codes apply. The `if` captures the code even under `set -e`:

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
> Without `--source`, `check law` also exits with 1 when it can't get the publisher's file, because the cache lacks it or the download failed. The citation may be fine. If the problem says `is not in the cache`, make sure the address it names is the publisher's, add `--fetch` and check again.
>
> With or without `--source`, CLI 0.4.0 also exits with 1 when the cache or the Source holds the file but the citation has no `publisher_url`. The schema allows leaving it out. If the problem says `no source and no publisher_url names the document`, add the publisher's address and check again.

For a single citation, the same problem can give a different code with `--source`:

| Problem | Without `--source` | With `--source` |
|---|---|---|
| The file isn't valid JSON | 1 | 2 |
| The citation doesn't follow the schema | 1, or 2 if `fingerprint`, `span` or `regulation` is missing | 2 |
| The publisher's file isn't in the cache, or the Source doesn't hold the edition | 1 | 3 if nothing fails |
| The passage is within bounds but has no `span.fingerprint` | 0 if nothing fails | 3 if nothing fails |

With `--source`, `check` also exits with 2 when a package file it needs is missing or differs from `source.json`.

Code 0 covers what was checked. Read both `note` and `skip` lines, even with `passed: true` and `not_checkable: 0`. For example, [checking a seal](checking-a-seal.md#checking-the-statement) can pass without checking the data or the time proof.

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
  "tool": "check 0.4.0",
  "kind": "a test vector",
  "passed": false,
  "failures": 1,
  "not_checkable": 0,
  "lines": [
    {
      "status": "fail",
      "label": "broken.json 1 citation(s), with the vector's sources and fault row: verification failed",
      "problems": [
        "the span of sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3 is not sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b"
      ]
    }
  ]
}
```

Use `status` to find failures across versions. The wording of `label` changed in CLI 0.2.0.

For this vector, `lines` holds the individual checks. If you have [jq](https://jqlang.org), you can print only the problems. A pipe ends with the exit code of `jq`, so take the code of `check` in a separate step, as above:

```sh
check law broken.json --cache vlrs/checker/cache --json | jq -r '.lines[] | select(.status == "fail") | .problems[]'
```

```text
the span of sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3 is not sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b
```

### Reading a citation result

From CLI 0.3.0, read `checks` as well as `lines` for a single citation. A quotation can lose a word while every line in `lines` still says `ok`. Use the files from [article 20](checking-a-citation.md#changing-one-claim) to see which claim failed:

```sh
code=0
check law article20.json --source package --pin "${PIN:?Set the Source pin}" --text omitted.txt --json > omitted.json || code=$?
echo "$code"
jq -c '.checks.fidelity["bwb-lids-v1"]' omitted.json
```

The command reports a contradiction even though the document and passage match:

```text
1
{"status":"contradicted","reason":"number_or_text_differs"}
```

Each claim has a `status` (`confirmed`, `contradicted` or `insufficient_evidence`) and a `reason`. Read only claims the report includes. A missing claim gives no assurance.

| JSON field | What to look for |
|---|---|
| `checks.integrity` | `document` and `passage` can differ |
| `source` | The fingerprint of `source.json` for the package used. A pin identifies the file, not its author |
| `checks.validity` | `article`, `paragraph`, `unit_status`, `as_of`, `as_known_on` and `edition` when the evidence allows. For a whole article, `whole_article` means the citation names no separate paragraph |
| `checks.fidelity` | `bwb-lids-v1` when you supply `--text` |
| `diagnostics` | From CLI 0.4.0, without `--source`: what went wrong with the publisher's file. The `reason` is `document_not_cached`, `publisher_document_mismatch` or `cached_document_mismatch`. A failed download has no entry |

`passed` describes the command as a whole. `failures` counts failed lines and contradictions in Validity and Fidelity. `not_checkable` counts skipped lines and claims with insufficient evidence. A wrong Source pin gives exit 2 and only an `error` in JSON.

> [!WARNING]
> Without `span.fingerprint`, a passage within bounds can give `passed: true` and exit 0 in a cache check. Its Integrity status is still `insufficient_evidence`. With `--source` the same gap gives exit 3 if nothing fails.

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

`check register missing.json --json` writes plain text to standard error. `check register --bogus --json` writes JSON to standard output. Both exit with 2. A write failure may leave only standard error. Check the exit code before you parse the output.

## Next steps

To run checks on every push, see [GitHub Actions](github-actions.md). To check a register from PHP, see [VCRS for PHP](vcrs-php.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0, `checkablelaw/vlrs` at commit `8bdc2ca` and `checkablelaw/vcrs` at commit `369e9ad`, on macOS, Apple silicon.

On 27 December 2026 we reproduced the register counts with VCRS `5633573` and ran the missing file and unknown option examples for `check register` with CLI 0.1.0 (`49dd71f`) on Debian 13, x86_64. We compared the broken vector at VLRS `4a7c90a` with the 0.2.0 candidate (`d08f6a6`).

We checked the single citation results and all four exit codes with the published CLI 0.3.0 (`190a6a8`) on Debian 13, x86_64, on 27 December 2026.

On 2 January 2027 we ran each row of the table and a citation without `publisher_url`, all with and without `--source`. We also ran a wrong pin, missing and altered package files, failed downloads, the three `diagnostics` reasons and a quotation that lost a word. We used made-up citations and packages with CLI 0.4.0 (`044f879`), built from the Git tag with Rust 1.88.0, and with the published binary, on Debian 13, x86_64. CLI 0.3.0 gave the same exit codes and no `diagnostics`. With both 0.4.0 binaries we also ran the broken vector at VLRS `e59ef27`. We didn't run the article 20 example again.
