# Introduction

- [Meet Checkable Law](#meet-checkable-law)
- [The standards](#the-standards)
- [The tools](#the-tools)
- [What a check covers](#what-a-check-covers)
- [Who runs it](#who-runs-it)
- [Next steps](#next-steps)

## Meet Checkable Law

Checkable Law publishes open standards and tools for legal claims that anyone can check. If your software, your research or your register says something about the law, these help someone else verify it without having to trust you.

Imagine your application tells a customer what article 119a said on 1 June 2019. To check that, the customer needs to know which version of the law you read, where the article sits in it and which bytes you saw. A checkable citation states all three. Anyone with a copy of the publisher's file can then check it against the fingerprint and read the same bytes you did.

## The standards

A standard sets what a claim must state and how anyone checks it. There are four, each at its own stage:

| Standard | What it covers |
|---|---|
| [VLRS](https://vlrs.org), the Verified Legal Reference Standard | How to cite a text of law down to the byte, and how to resolve a reference between provisions against a date |
| [VCRS](https://vcrs.org), the Verified Claimant Register Standard | How a claimant register shows who stands behind a collective action |
| [SEAL](https://github.com/checkablelaw/seal) | The fingerprint, the canonical JSON and the statement that VLRS and VCRS rest on |
| [CLFS](https://github.com/checkablelaw/clfs) | A proposed format for exchanging reports about faults in published law |

VLRS, VCRS and CLFS are drafts for consultation. SEAL 1.0 is released.

You can comment on the CLFS format, but you can't submit a report about a fault: no intake is open. [The standards](standards.md#clfs) says where to comment.

## The tools

You don't have to implement a standard to use it. These tools run the checks for you:

| Tool | What it does |
|---|---|
| [Checkable CLI](https://github.com/checkablelaw/cli) | Checks law, registers and seals from your terminal with one command, `check` |
| [VCRS for PHP](https://github.com/checkablelaw/vcrs-php) | Validates a claimant register from PHP |
| [GitHub Actions](https://github.com/checkablelaw/actions) | Runs a check in your repository's workflow. [VLRS check](vlrs-check.md) tests that a project's `formalisation.json` and fault rows match the shared format. A fault row is one entry that describes a possible problem with a reference |

Checkable CLI and VCRS for PHP are pre-releases. The GitHub Actions are in alpha and have no release yet. Release 0.1.0 of Checkable CLI doesn't check CLFS.

If you would rather write your own, VLRS, VCRS and SEAL publish test vectors: cases with the answer an implementation must give.

## What a check covers

When `check` passes a citation, the bytes it points at match its fingerprints. It leaves the reading to you: open those bytes and confirm that they are the article the citation names.

> [!WARNING]
> A pass doesn't show what the text means, that it governs your case or that the publisher still serves the same file. The publisher's file may itself be a consolidated text, while the authentic law is published elsewhere. Nothing here is legal advice.

[Section 5.5 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#55-what-a-checked-citation-does-not-show) sets out these limits.

## Who runs it

[Steddle Group B.V.](https://steddle.com) hosts Checkable Law and drafts the standards. It also runs services that implement them, so it has an interest in them. Conformance never depends on a Steddle product. [The draft governance](https://github.com/checkablelaw/.github/blob/main/GOVERNANCE.md) says who decides.

## Next steps

[Install Checkable CLI](installation.md), then [run your first check](first-check.md) on a real citation of Dutch law. If you work with a claimant register or a sealed file, go from the installation to [checking a register](checking-a-register.md) or [checking a seal](checking-a-seal.md).
