# What a check proves

- [Introduction](#introduction)
- [What each check covers](#what-each-check-covers)
- [Labels are not checked](#labels-are-not-checked)
- [Runs are checked for format](#runs-are-checked-for-format)
- [Reporting a result](#reporting-a-result)
- [Next steps](#next-steps)

## Introduction

When `check` prints `ok`, it has compared something specific, and what it compared depends on the kind of file. Know the difference before you tell a client, a court or a colleague that something has been checked.

## What each check covers

| You check | A pass shows | A pass leaves open |
|---|---|---|
| A citation | The file you hold has the fingerprint the citation states, and so has the passage if the citation gives it one | Where the file came from, whether the passage is the article named, and whether it applies to your case |
| A reference | The same for its source and, if it cites one, its target. If it states a result, that the result follows from its dates | Whether the drafter meant that article, and what the law says about it |
| A run's folder | Every row has the right format, and every version named is the one checked | Whether the bytes behind each row match |
| A register | The grades, counts, root and manifest follow from the facts in the export | Whether those facts are true, and which level the register meets |
| A seal | The statement follows Seal's rules, and the files you give are the ones it names | When it was sealed and who sealed it |

None of these checks gives a legal opinion. A matching file isn't always the authentic law either: a publisher may serve a consolidated text, and the citation then says so with the caveat [`not_authentic`](citations-and-dates.md#caveats). What a register can claim is for an auditor to establish.

## Labels are not checked

`check` compares fingerprints with bytes. The name of the article is a label beside them, and `check` doesn't compare it. To see this, change the article number in a valid citation. You need the [VLRS repository](https://github.com/checkablelaw/vlrs) for this:

```sh
sed 's/"number": "119a"/"number": "120"/' vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json > relabelled.json
check law relabelled.json --cache vlrs/checker/cache
```

The citation now claims to be article 120, and it still passes:

```text
checking a test vector
ok   relabelled.json against vector.schema.json
ok   relabelled.json names the version checked, 0.1.0-beta.1
ok   relabelled.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
```

The bytes are still those of article 119a. Reading them is the last step of the check, and VLRS gives it to the reader. [Your first check](first-check.md#verifying-it-without-checkable-cli) shows how to cut the passage out of the file.

## Runs are checked for format

A run is a batch of checks published together. It can hold thousands of rows, and `check law` reads each one against its schema. It doesn't hash the publisher's files behind them. The same goes for a `.jsonl` file of references or fault rows.

> [!WARNING]
> A run still passes when a row states the wrong fingerprint.

To check the bytes behind a reference in a run, copy its `source` to a file of its own. If the row doesn't say where the file came from, add the publisher's address as `publisher_url`. None of the rows in the VLRS repository's Dutch run has one. Then [check it as a citation](checking-law.md#checking-your-own-citation) with `--fetch`.

## Reporting a result

Say what you checked and with what. "Checked with Checkable CLI 0.1.0 against VLRS 0.1.0-beta.1: the file and the passage match the fingerprints in the citation" is a statement anyone can repeat. "Verified by Checkable Law" isn't, because Checkable Law certifies no one's result.

## Next steps

Continue with [checking law](checking-law.md), [checking a register](checking-a-register.md) or [checking a seal](checking-a-seal.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon.
