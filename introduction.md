# Introduction

- [What you can do with it](#what-you-can-do-with-it)
- [The standards](#the-standards)
- [The tools](#the-tools)
- [What isn't open yet](#what-isnt-open-yet)
- [What a check covers](#what-a-check-covers)
- [Who runs it](#who-runs-it)
- [Next steps](#next-steps)

## What you can do with it

Checkable Law helps you show what the law said on a given day, so that someone else can check it without having to trust you. It also covers two other things people have to take on trust: who stands behind a collective action, and whether a file has changed.

Suppose your application, or your legal opinion, says what article 119a of Book 6 of the Dutch Civil Code said on 1 June 2019. To check that, a reader needs to know which version of the law you read and where the article stands in it. A checkable citation states both. It also gives the file's [fingerprint](fingerprints.md), a code that changes when the file changes. Anyone can then fetch the publisher's file, compare the fingerprint and read what you read.

If you're a lawyer, start with [what a check proves](what-a-check-proves.md). It says what you can rely on and what you still have to judge yourself. If you build software, [install Checkable CLI](installation.md) and [run your first check](first-check.md).

## The standards

A standard says what a claim must state and how anyone checks it. There are four:

| Standard | What it covers | State |
|---|---|---|
| [VLRS](https://vlrs.org), the Verified Legal Reference Standard | How to cite a law, and how to follow a reference from one provision to another on a given day | Draft for consultation |
| [VCRS](https://vcrs.org), the Verified Claimant Register Standard | How a claimant register shows who stands behind a collective action | Draft for consultation |
| [SEAL](https://github.com/checkablelaw/seal) | How to take a file's fingerprint and fix it in time. VLRS and VCRS use its fingerprints | Released, version 1.0 |
| [CLFS](https://github.com/checkablelaw/clfs) | How to report a fault in published law | Draft for comment, without a release |

[The standards](standards.md) helps you choose one and shows where to find the version to cite.

## The tools

You don't have to implement a standard to use it. These tools run the checks for you:

| Tool | What it does | State |
|---|---|---|
| [Checkable CLI](installation.md) | Checks law, registers and seals from your terminal with one command, `check` | Release 0.1.0 |
| [VCRS for PHP](vcrs-for-php.md) | Checks a claimant register from your own PHP code | No release yet |
| [GitHub Actions](github-actions.md) | Run checks in your repository's workflow. The first, `vlrs-check`, checks the format of a project's list of faulty references on every push | Alpha, no release yet |
| [Benchmark](benchmark.md) | Tests how a tool looks up and cites the law of a given day, on made-up law | Alpha, no release yet |

If you would rather write your own checker, VLRS, VCRS and SEAL publish test vectors: cases with the answer an implementation must give.

## What isn't open yet

Two parts of Checkable Law are still being built:

- **Looking up the law.** [Sources](sources.md) hold the publishers' files, and a program called the Engine finds the passage that was in force on a day. You can't download either yet.
- **Reporting a fault.** [Findings](findings.md) will record faults in published law. You can follow a made-up example and comment on the format, but you can't send in a report.

## What a check covers

When `check` passes a citation, you have the exact file and passage it points at. It leaves the reading to you: open the passage and confirm that it's the article the citation names.

> [!WARNING]
> A pass doesn't show what the text means, that it governs your case or that the publisher still serves the same file. The publisher's file may itself be a consolidated text, while the authentic law is published elsewhere. Nothing here is legal advice.

[Section 5.5 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#55-what-a-checked-citation-does-not-show) sets out these limits.

## Who runs it

[Steddle Group B.V.](https://steddle.com) runs Checkable Law for now. It drafts the standards, maintains the tools and pays for the hosting. It also runs services that implement the standards, so it has an interest in them.

You never need a Steddle product to meet a standard. The texts and the tools are free to use, and anyone may build their own. The aim is for Checkable Law to stand on its own, with its own legal entity and more than one maintainer. [The draft governance](https://github.com/checkablelaw/.github/blob/main/GOVERNANCE.md) says who decides until then.

## Next steps

[Install Checkable CLI](installation.md), then [run your first check](first-check.md) on a real citation of Dutch law. If you work with a claimant register or a sealed file, go from the installation to [checking a register](checking-a-register.md) or [checking a seal](checking-a-seal.md).
