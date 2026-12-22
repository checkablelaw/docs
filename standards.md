# The standards

- [Introduction](#introduction)
- [Choosing a standard](#choosing-a-standard)
- [VLRS](#vlrs)
- [VCRS](#vcrs)
- [SEAL](#seal)
- [CLFS](#clfs)
- [Versions and citing](#versions-and-citing)
- [Building your own checker](#building-your-own-checker)

## Introduction

These docs explain how to use the standards. The rules are in the standards themselves, and where the two differ, the standard decides.

## Choosing a standard

| You want to | Use |
|---|---|
| Cite a law so that someone else can check it | [VLRS](#vlrs) |
| Record that one provision refers to another that no longer exists | [VLRS](#vlrs) |
| Show who stands behind a collective action | [VCRS](#vcrs) |
| Show that a file existed no later than a certain time | [SEAL](#seal) |
| Comment on a format for reports about faults in published law | [CLFS](#clfs) |

VLRS and VCRS both rest on SEAL for their fingerprints, so you use it even when you don't read it.

## VLRS

The Verified Legal Reference Standard covers citations of law and references between provisions. Start with [the core](https://vlrs.org/core), which is the same in every jurisdiction. An annex then maps it to one publisher's register. The Netherlands has [the first annex](https://github.com/checkablelaw/vlrs/blob/main/annexes/nl.md).

The current release is 0.1.0-beta.1, and 0.1.0-beta.2 is open for comment. The source is in [checkablelaw/vlrs](https://github.com/checkablelaw/vlrs).

## VCRS

The Verified Claimant Register Standard covers the register of people behind a collective action. [The core](https://vcrs.org/core) sets how a record is graded, how coverage is measured and what an auditor checks. Each annex covers one country. It keeps apart what the law requires, what VCRS asks beyond the law before you can claim a level, and what it only recommends.

If you sit on the board of a representative organisation, [the self-assessment](https://github.com/checkablelaw/vcrs/blob/main/checklist/self-assessment.md) asks the same things as plain questions.

The current release is 0.2.0-beta.1, and 0.2.0-beta.2 is open for comment. The source is in [checkablelaw/vcrs](https://github.com/checkablelaw/vcrs).

## SEAL

SEAL covers the fingerprint, the canonical form of JSON and the statement that names sealed files. [The specification](https://github.com/checkablelaw/seal/blob/main/SPEC.md) is short enough to read in one sitting. The current release is 1.0.

## CLFS

CLFS is a proposed format for exchanging reports about faults in published law. It's a draft for comment and has no release. [Its README](https://github.com/checkablelaw/clfs#formats) lists the formats and the state of each one. Release 0.1.0 of Checkable CLI doesn't check them.

To comment on the format, [open an issue](https://github.com/checkablelaw/clfs/issues).

> [!WARNING]
> Don't put a real report in an issue. Issues are public, and no intake for reports is open.

## Versions and citing

A released version never changes and keeps its own address, so you can cite it in a filing or a contract. A draft changes until its release. [VLRS](https://vlrs.org/versions) and [VCRS](https://vcrs.org/versions) each list their versions.

Name the version, the core and the annex, with the address of that version:

```text
VLRS 0.1.0-beta.1, core and Annex NL, https://vlrs.org/v/0.1.0-beta.1
```

> [!NOTE]
> A tool has its own version number. Run `check --supports` to see [which versions of the standards](installation.md#supported-versions) your copy checks against.

## Building your own checker

You don't need our tools to follow a standard. VLRS, VCRS and SEAL publish test vectors, which are cases with the answer an implementation must give. If your program gives every answer, it agrees with the standard on every case the vectors cover.

You'll find them in the `vectors` folder of each of those repositories. The text, the schemas and the vectors of these three standards are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
