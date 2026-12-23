# Benchmark

- [Introduction](#introduction)
- [Running it](#running-it)
- [Reading the result](#reading-the-result)
- [Testing your own tool](#testing-your-own-tool)
    - [The missing edition](#the-missing-edition)
    - [Cases of your own](#cases-of-your-own)
- [What a result doesn't show](#what-a-result-doesnt-show)
- [Next steps](#next-steps)

## Introduction

A quote can be word for word and still be wrong, because the law had changed by the day it was used for. The [Checkable Law Benchmark](https://github.com/checkablelaw/benchmark) tests whether a tool notices. It asks the tool for the law of a given day and compares each answer with the right one, down to the byte.

It has 108 checks, all on made-up law. With this page you can run them against recorded answers and then against a tool of your own. To see the idea without installing anything, [try seven cases in your browser](https://checkablelaw.org/benchmark).

> [!NOTE]
> The Benchmark is in alpha and has no release. It runs on Linux on x86_64 only.

## Running it

You need Git, [rustup](https://rustup.rs) and a C compiler. Clone the repository, build the runner and run it on the recorded answers:

```sh
git clone https://github.com/checkablelaw/benchmark
cd benchmark
rustup toolchain install --no-self-update
cargo build --release --locked --offline
target/release/checkable-benchmark run --suite suite.json --recording recordings/engine-728f1f8.json --date 2026-12-22 --out out
```

The recording holds the answers of the [Engine](sources.md), which isn't public. A run on it shows that the runner works. It says nothing about the Engine as it is today.

The summary starts with the counts:

```text
## Checkable Law benchmark: the only failures are known issues, and they do not count as passed

> SYNTHETIC: every Source in this run was invented. It says nothing about real law.

| | passed | refused | unsupported | skipped | failed | missing |
|---|---:|---:|---:|---:|---:|---:|
| **All checks** | 72 | 22 | 9 | 3 | 2 | 0 |
```

The folder `out` holds the same summary, and every check in `result.json`. To confirm that you got the published result, compare the two files:

```sh
cmp out/result.json base/synthetic.json
```

When they're the same, `cmp` prints nothing.

## Reading the result

Each check ends in one of these columns:

| Column | What it means |
|---|---|
| passed | The tool gave the right answer |
| refused | The tool refused something it had to refuse, for the right reason |
| unsupported | The tool can't do this |
| skipped | This run couldn't check it, for instance because it needs the network |
| failed | Anything else |
| missing | The check gave no outcome |

Only the first two count in the tool's favour. The two failures above are known issues in the recorded answers. They still count as failed, but the run exits with 0. A new failure gives exit code 1.

## Testing your own tool

The runner talks to your tool through an adapter, a small program that reads one question as JSON and writes one answer. This one answers every question with 'unsupported', so you can see it work before you connect anything:

```sh
cat > my-adapter <<'PY'
#!/usr/bin/env python3
import json
import sys

call = json.load(sys.stdin)
print(json.dumps({
    "contract": "checkablelaw.benchmark-reply/0.1",
    "outcome": "unsupported",
    "code": "not_written_yet",
}))
PY
chmod +x my-adapter
target/release/checkable-benchmark run --suite suite.json --adapter ./my-adapter --tool-name my-tool --out my-out
```

```text
| **All checks** | 4 | 0 | 102 | 2 | 0 | 0 |
```

The four that pass look at the made-up files themselves and not at your tool. From here, `call["operation"]` tells you what the runner asks: `install`, `lookup` or `verify-citation`. [The adapter protocol](https://github.com/checkablelaw/benchmark/blob/main/docs/adapter.md) says what each one needs in return. For complete examples, see the answers in `recordings/engine-728f1f8.json` and the packages in `fixtures`.

### The missing edition

The case `missing-edition` asks for a day whose edition the Source lists but doesn't hold. The right answer is `edition_not_held`, with the name of that edition and no text. The runner checks the outcome and the name separately, as you can see in the result for the recorded answers:

```sh
grep -A 5 '"id": "synthetic-nl/missing-edition' out/result.json
```

```text
      "id": "synthetic-nl/missing-edition/outcome",
      "kind": "missing_edition",
      "known_issue": null,
      "layer": "engine_retrieval",
      "observed": "edition_not_held",
      "outcome": "expected_refusal",
--
      "id": "synthetic-nl/missing-edition/edition",
      "kind": "missing_edition",
      "known_issue": null,
      "layer": "editions",
      "observed": "2023-01-01_0",
      "outcome": "success",
```

This differs from a day for which the publisher lists two editions, such as [1 January 2024 for Book 7 of the Dutch Civil Code](citations-and-dates.md#one-day-in-the-law-two-files). There, nothing is missing, and a second date settles which one you get. The Benchmark has no case for that yet.

### Cases of your own

You can also write [cases of your own](https://github.com/checkablelaw/benchmark/blob/main/docs/pack.md), about real law if you like. Keep those outside the repository.

## What a result doesn't show

> [!WARNING]
> A good result doesn't show that a tool is right about real law. Every law in these cases was invented.

The Benchmark doesn't judge legal reasoning or answers written by an AI model, and it doesn't measure speed. There's no ranking of tools.

## Next steps

To check one real citation, use [Checkable CLI](first-check.md). To see which answers a tool should keep apart, read about [Sources](sources.md#what-an-answer-tells-you).

---

Checked on 23 December 2026 with `checkablelaw/benchmark` at commit `d4c67f4`, on Linux, x86_64.
