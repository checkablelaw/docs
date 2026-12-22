# Introduction

Checkable Law publishes open standards and tools for legal claims that anyone can check. Use them when your software, your research or your register makes a claim about law, and someone else has to be able to verify it.

Take the sentence "Article 119a said this on 1 June 2019". To check it, a reader needs to know which version of the text you read, where the article sits in it, and whether the text has changed since. A checkable citation carries all three. The reader fetches the publisher's file, computes its fingerprint, cuts out the same bytes and reads them, without trusting you or us.

## Standards

A standard says what a claim must state and how anyone checks it.

| Standard | What it covers | Read it |
|---|---|---|
| VLRS, the Verified Legal Reference Standard | How to cite a text of law down to the byte, and how to resolve a reference between provisions against a date | [vlrs.org](https://vlrs.org) |
| VCRS, the Verified Claimant Register Standard | How a claimant register shows who stands behind a collective action | [vcrs.org](https://vcrs.org) |
| Seal | The fingerprint, the canonical JSON and the statement that VLRS and VCRS rest on | [checkablelaw/seal](https://github.com/checkablelaw/seal) |

VLRS and VCRS are drafts for consultation. Seal 1.0 is released.

## Tools

A tool runs the checks a standard describes. You can also write your own: each standard publishes test vectors, which are cases with the answer an implementation must give.

| Tool | What it does |
|---|---|
| [Checkable CLI](https://github.com/checkablelaw/checkable-cli) | `check`, one binary that checks law against VLRS, registers against VCRS and seals against Seal |
| [VCRS for PHP](https://github.com/checkablelaw/vcrs-php) | Validates a claimant register from PHP |
| [VLRS check](https://github.com/checkablelaw/vlrs-check) | Checks the shape of a repository's fault rows in GitHub Actions |

Checkable CLI and VCRS for PHP are pre-releases.

## What a check covers

When `check` passes a citation, the bytes it points at match its fingerprints. You still read those bytes to confirm they are the article the citation names. A pass doesn't show what the text means, that it governs your case, or that the publisher still serves the same file. [Section 5.5 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#55-what-a-checked-citation-does-not-show) lists the limits.

The official publisher stays the authority on the law. Nothing here is legal advice.

## Who runs it

[Steddle Group B.V.](https://steddle.com) hosts Checkable Law and drafts the standards. It also runs services that implement them, so it has an interest in them. Conformance never depends on a Steddle product. [The governance](https://github.com/checkablelaw/.github/blob/main/GOVERNANCE.md) says who decides.

## Next

[Install Checkable CLI](installation.md), then [run your first check](first-check.md).
