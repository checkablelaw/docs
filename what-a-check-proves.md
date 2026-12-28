# What a check proves

- [Introduction](#introduction)
- [What each check covers](#what-each-check-covers)
- [When the passage has no fingerprint](#when-the-passage-has-no-fingerprint)
- [Labels and dates without a Source](#labels-and-dates-without-a-source)
- [An offline check doesn't show the origin](#an-offline-check-doesnt-show-the-origin)
- [Runs are checked for format](#runs-are-checked-for-format)
- [Reporting a result](#reporting-a-result)
- [Next steps](#next-steps)

## Introduction

When `check` prints `ok`, it has compared something specific, and what it compared depends on the kind of file. Know the difference before you tell a client, a court or a colleague that something has been checked.

## What each check covers

| You check | A pass shows | A pass leaves open |
|---|---|---|
| A citation without `--source` | The file you hold has the fingerprint the citation states, and so has the passage if the citation gives it one | Where the file came from, whether the passage is the article named, whether that version applied on the day asked about, and whether it governs your case |
| A citation with `--source` in CLI 0.3.0 | The package supports the reported claims about the provision and dates. With `--text`, the [numbered BWB text](checking-a-citation.md#supported-bwb-text) matches too | Whether the package is trustworthy and which rule governs your case |
| A reference | The fingerprints match for its source and for its target if it cites one. A result it states follows from its dates | Whether the drafter meant that article, and what the law says about it |
| A run's folder | Every row has the right format, and every version named is the one checked | Whether the bytes behind each row match |
| A register | The grades, counts, root and manifest follow from the facts in the export | Whether those facts are true, and which level the register meets |
| A seal | The statement follows the rules of SEAL, the Standard for Evidence Anchoring and Linking, and the files you give are the ones it names | When it was sealed and who sealed it |

None of these checks gives a legal opinion. A matching file may also be a consolidated text instead of the authentic law. The citation should then carry the caveat [`not_authentic`](citations-and-dates.md#caveats), but `check` passes one without it. For a register, an auditor establishes which level it can claim.

## When the passage has no fingerprint

Take `tv.json` from [your first check](first-check.md#writing-the-citation). With CLI 0.1.0 and `jq`, put the end beyond the file in two copies. Remove the passage fingerprint from the second copy:

```sh
check law tv.json --fetch --cache cache
jq '.span.end=99999999' tv.json > with-hash.json
jq 'del(.span.fingerprint) | .span.end=99999999' tv.json > no-hash.json
```

Run these separately. In CLI 0.1.0 the first fails with exit code 1. The second exits with 0 and still mentions the span in its success line.

```sh
check law with-hash.json --cache cache
check law no-hash.json --cache cache
```

CLI 0.2.0 rejects both copies with exit code 1. With the original positions and no `span.fingerprint`, both versions exit with 0. CLI 0.2.0 says it checked only the bounds. Only claim the passage matched if the citation included `span.fingerprint` and the check passed.

## Labels and dates without a Source

Without `--source`, a fingerprint check doesn't compare the article number or the dates in the citation. To see this, change the article number in a valid citation. You need the repository of the [Verified Legal Reference Standard](https://github.com/checkablelaw/vlrs) (VLRS) for this:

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

A wrong date passes too. This citation asks about 1 June 2019, and its `in_force` period runs from 1 April to 20 July 2019. Change the day it asks about to 1 June 2025:

```sh
sed 's/"as_of": "2019-06-01"/"as_of": "2025-06-01"/' vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json > late.json
check law late.json --cache vlrs/checker/cache
```

The citation now gives the text of 2019 as the law of 2025, and it still passes:

```text
checking a test vector
ok   late.json against vector.schema.json
ok   late.json names the version checked, 0.1.0-beta.1
ok   late.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
```

Compare `as_of` with the period the publisher states for that version. The default check doesn't compare `in_force` with the publisher's dates either. For a single citation, CLI 0.3.0 can [compare labels and dates with a Source](checking-a-citation.md#integrity-fidelity-and-validity).

## An offline check doesn't show the origin

In a cache check without `--fetch`, `check` compares the citation with a copy on your disk. If someone changes that copy and puts the new fingerprints in the citation, the check passes, even with the publisher's real address in `publisher_url`.

With `--fetch`, `check` downloads only what the cache folder lacks, so it still accepts that changed copy if it's already there, as long as the citation states its fingerprints. To compare the citation with the file the publisher serves today, name a new, empty folder:

```sh
check law vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json --cache fresh --fetch
```

```text
got  https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml
got  https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/manifest.xml
checking a test vector
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json against vector.schema.json
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json names the version checked, 0.1.0-beta.1
skip vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json manifest BWBR0005289: the publisher now serves another manifest than the one read on 2026-12-10
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
```

The `skip` line means that the publisher has updated its list of versions since the citation was made. The last line shows that the file itself still matches. If the publisher serves a different file, the check fails with `the publisher served other bytes`.

`check` downloads from any address the file gives, so confirm that it's the publisher's own. In a citation, that address is `publisher_url`. In a test vector such as this one, it's the `url` under `sources`.

## Runs are checked for format

A run is a batch of checks published together. It can hold thousands of rows, and `check law` reads each one against its schema. It doesn't hash the publisher's files behind them. The same goes for a `.jsonl` file of references or fault rows.

> [!WARNING]
> A run still passes when a row states the wrong fingerprint.

To check the source file behind a reference, copy the row's `source` to a file of its own. Add `publisher_url` if missing. Then [check it as a citation](checking-a-citation.md#checking-your-own-citation) with `--fetch`.

Of the 146 rows in `runs/nl/results/references.jsonl`, 141 give both `source.span` and `reference_span`. None gives a fingerprint for either span. Cut out the [passage](first-check.md#verifying-it-without-checkable-cli) and the reference at the stated byte positions. Check that the first contains the provision and the second names the target. The other five rows give neither span. Locate both passages yourself in the publisher's file.

## Reporting a result

Say what you checked and with what. "Checked with Checkable CLI 0.1.0 against VLRS 0.1.0-beta.1: the file and the passage match the fingerprints in the citation" is a statement anyone can repeat. "Verified by Checkable Law" isn't, because Checkable Law certifies no one's result.

## Next steps

Continue with [checking a citation](checking-a-citation.md), [checking a register](checking-a-register.md) or [checking a seal](checking-a-seal.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon. The examples about labels, dates and origin ran on 23 December 2026 at commit `e78a71b`, on Debian 13, x86_64.

On 27 December 2026 we compared the span examples with CLI 0.1.0 (`49dd71f`) and the 0.2.0 candidate (`d08f6a6`) on Debian 13, x86_64. We counted the Dutch references at VLRS `4a7c90a`.
