# Introduction

- [What you can do with it](#what-you-can-do-with-it)
- [The standards](#the-standards)
- [The tools](#the-tools)
- [What isn't open yet](#what-isnt-open-yet)
- [What a check covers](#what-a-check-covers)
- [Who runs it](#who-runs-it)
- [Next steps](#next-steps)

## What you can do with it

Checkable Law builds open tools for software that uses the law. They let you show people the passage behind an answer, the date it applied and the publisher's original file, so they can check it themselves.

Take a TV that breaks eight months after you bought it in a Dutch shop. Who has to prove when the fault began? The Dutch Civil Code presumes that a fault was there at delivery if it shows soon enough. How soon depends on the day you bought the TV:

| Bought on | Shows within | Article |
|---|---|---|
| 15 June 2020 | six months | 7:18(2) |
| 15 June 2022 | one year | 7:18a(2) |

Both rules have exceptions, and neither sets the length of a warranty. An app that always answers from the latest text gets the first TV wrong, and its user can't see why.

A checkable citation names the article, the version of the law and the day you asked about. It also gives the file's [fingerprint](fingerprints.md), a code that changes when the file changes. Anyone can then fetch the publisher's file, compare the fingerprint and read what you read.

If you're a lawyer, start with [what a check proves](what-a-check-proves.md). It says what you can rely on and what you still have to judge yourself. If you build software, [install Checkable CLI](installation.md) and [check the citation for the second TV](first-check.md).

The same approach covers two other things people have to take on trust: [who stands behind a collective action](checking-a-register.md), and [whether a file has changed](checking-a-seal.md).

## The standards

A standard says what a claim must state and how anyone checks it. There are four:

| Standard | What it covers | State |
|---|---|---|
| [VLRS](https://checkablelaw.org/standards/vlrs), the Verified Legal Reference Standard | How to cite a law, and how to follow a reference from one provision to another on a given day | Draft for consultation, latest release 0.1.0-beta.1 |
| [VCRS](https://checkablelaw.org/standards/vcrs), the Verified Claimant Register Standard | How a claimant register shows who stands behind a collective action | Draft for consultation, latest release 0.2.0-beta.1 |
| [SEAL](https://checkablelaw.org/standards/seal), the Standard for Evidence Anchoring and Linking | How to take a file's fingerprint and fix it in time. VLRS and VCRS use its fingerprints | Released, version 1.0 |
| [CLFS](https://checkablelaw.org/standards/clfs), the Checkable Law Finding Standard | How to report a fault in published law | Draft for comment, without a release |

These docs explain how to use the standards. The rules are in the standards themselves, and where the two differ, the standard decides.

Each released version of VLRS and VCRS keeps its own address, which you can cite in a filing or a contract. Find it under [the versions of VLRS](https://checkablelaw.org/standards/vlrs/versions) or [of VCRS](https://checkablelaw.org/standards/vcrs/versions).

## The tools

You don't have to implement a standard to use it. These tools run the checks for you:

| Tool | What it does | State |
|---|---|---|
| [Checkable CLI](installation.md) | Checks law, registers and seals from your terminal with one command, `check` | Release 0.4.0 |
| [VCRS for PHP](vcrs-php.md) | Checks a claimant register from your own PHP code | No release yet |
| [SEAL for PHP](seal-php.md) | Takes fingerprints, and writes and reads SEAL statements from your own PHP code. Maintained by Steddle | Release 0.1.1 |
| [GitHub Actions](github-actions.md) | Run checks in your repository's workflow. The first, `vlrs-check`, checks the format of a project's list of faulty references on every push | Alpha, no release yet |
| [Benchmark](benchmark.md) | Tests how a tool looks up and cites the law of a given day, on made-up law | Alpha, no release yet |

If you would rather write your own checker, VLRS, VCRS and SEAL publish test vectors in the `vectors` folder of their repositories: cases with the answer an implementation must give.

## What isn't open yet

You can't look up the law with Checkable Law yet. [Sources](sources.md) hold the publishers' files, and a program called the Engine finds the passage in the edition that was in force on a day. Both are still being built, and you can't download either.

You can't report a fault yet either. [Findings](findings.md) will record faults in published law. For now you can follow a made-up example and comment on the format.

## What a check covers

When `check` passes a citation, you have the exact file and passage it points at. It leaves the reading to you: open the passage and confirm that it's the article the citation names.

> [!WARNING]
> A pass doesn't show what the text means, that it governs your case or that the publisher still serves the same file. The publisher's file may itself be a consolidated text, while the authentic law is published elsewhere. Nothing here is legal advice.

[Section 5.5 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#55-what-a-checked-citation-does-not-show) sets out these limits.

## Who runs it

[Steddle Group B.V.](https://steddle.com) runs Checkable Law for now. It drafts the standards, maintains the tools and pays for the hosting. It also runs services that implement the standards, so it has an interest in them.

You never need a Steddle product to meet a standard. The texts and the tools are free to use, and anyone may build their own. The aim is for Checkable Law to stand on its own, with its own legal entity and more than one maintainer. [The draft governance](https://github.com/checkablelaw/.github/blob/main/GOVERNANCE.md) says who decides until then.

## Next steps

[Install Checkable CLI](installation.md), then [run your first check](first-check.md) on the law behind the TV. If you work with a claimant register or a sealed file, go from the installation to [checking a register](checking-a-register.md) or [checking a seal](checking-a-seal.md).
