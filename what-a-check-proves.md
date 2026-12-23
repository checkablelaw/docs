# What a check proves

- [Introduction](#introduction)
- [What each check covers](#what-each-check-covers)
- [Labels and dates are not checked](#labels-and-dates-are-not-checked)
- [An offline check doesn't show the origin](#an-offline-check-doesnt-show-the-origin)
- [Runs are checked for format](#runs-are-checked-for-format)
- [Reporting a result](#reporting-a-result)
- [Next steps](#next-steps)

## Introduction

When `check` prints `ok`, it has compared something specific, and what it compared depends on the kind of file. Know the difference before you tell a client, a court or a colleague that something has been checked.

## What each check covers

| You check | A pass shows | A pass leaves open |
|---|---|---|
| A citation | The file you hold has the fingerprint the citation states, and so has the passage if the citation gives it one | Where the file came from, whether the passage is the article named, whether that version applied on the day asked about, and whether it governs your case |
| A reference | The same for its source, and for its target if it cites one. A result it states follows from its dates | Whether the drafter meant that article, and what the law says about it |
| A run's folder | Every row has the right format, and every version named is the one checked | Whether the bytes behind each row match |
| A register | The grades, counts, root and manifest follow from the facts in the export | Whether those facts are true, and which level the register meets |
| A seal | The statement follows SEAL's rules, and the files you give are the ones it names | When it was sealed and who sealed it |

None of these checks gives a legal opinion. A matching file may also be a consolidated text instead of the authentic law. The citation should then carry the caveat [`not_authentic`](citations-and-dates.md#caveats), but `check` passes one without it. For a register, an auditor establishes which level it can claim.

## Labels and dates are not checked

`check` compares fingerprints with bytes. It doesn't compare the article number or the dates in the citation. To see this, change the article number in a valid citation. You need the [VLRS repository](https://github.com/checkablelaw/vlrs) for this:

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

Compare `as_of` with the period the publisher states for that version. `check` doesn't compare `in_force` with the publisher's dates either, so don't rely on the citation alone.

## An offline check doesn't show the origin

Without `--fetch`, `check` compares the citation with a copy on your disk. If someone changes that copy and puts the new fingerprints in the citation, the check passes, even with the publisher's real address in `publisher_url`.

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

To check the bytes behind a reference in a run, copy its `source` to a file of its own. If the row doesn't say where the file came from, as in the VLRS repository's Dutch run, add the publisher's address as `publisher_url`. Then [check it as a citation](checking-a-citation.md#checking-your-own-citation) with `--fetch`.

## Reporting a result

Say what you checked and with what. "Checked with Checkable CLI 0.1.0 against VLRS 0.1.0-beta.1: the file and the passage match the fingerprints in the citation" is a statement anyone can repeat. "Verified by Checkable Law" isn't, because Checkable Law certifies no one's result.

## Next steps

Continue with [checking a citation](checking-a-citation.md), [checking a register](checking-a-register.md) or [checking a seal](checking-a-seal.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon. The examples about labels, dates and origin ran on 23 December 2026 at commit `e78a71b`, on Debian 13, x86_64.
