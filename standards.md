# The standards

- [Introduction](#introduction)
- [Choosing a standard](#choosing-a-standard)
- [VLRS](#vlrs)
- [VCRS](#vcrs)
- [SEAL](#seal)
- [CLFS](#clfs)
- [Next steps](#next-steps)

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

VLRS is a draft for consultation. Its latest release is 0.1.0-beta.1, and 0.1.0-beta.2 is open for comment. The source is in [checkablelaw/vlrs](https://github.com/checkablelaw/vlrs).

## VCRS

The Verified Claimant Register Standard covers the register of people behind a collective action. [The core](https://vcrs.org/core) sets how a record is graded, how coverage is measured and what an auditor checks. Each annex covers one country. It keeps apart what the law requires, what VCRS asks beyond the law before you can claim a level, and what it only recommends.

If you sit on the board of a representative organisation, [the self-assessment](https://github.com/checkablelaw/vcrs/blob/main/checklist/self-assessment.md) asks the same things as plain questions.

VCRS is a draft for consultation. Its latest release is 0.2.0-beta.1, and 0.2.0-beta.2 is open for comment. The source is in [checkablelaw/vcrs](https://github.com/checkablelaw/vcrs).

## SEAL

SEAL covers how to take a file's fingerprint, how to write JSON data so that the same data always gives the same fingerprint, and the statement that names sealed files. [The specification](https://github.com/checkablelaw/seal/blob/main/SPEC.md) is short enough to read in one sitting. The current release is 1.0.

## CLFS

CLFS is a proposed format for reporting a fault in published law. It's a draft for comment and has no release. You can't send in a report yet. [Findings and CLFS](findings.md) shows how to check the example report and where to comment. The source is in [checkablelaw/clfs](https://github.com/checkablelaw/clfs).

## Next steps

Each released version of VLRS and VCRS keeps its own address, which you can cite in a filing or a contract. Find it under [the versions of VLRS](https://vlrs.org/versions) or [of VCRS](https://vcrs.org/versions). To build your own checker, use the test cases in the `vectors` folder of VLRS, VCRS or SEAL.

To see which versions your copy of Checkable CLI checks against, read [supported versions](installation.md#supported-versions).
