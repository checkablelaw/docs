# Citations and dates

- [Introduction](#introduction)
- [What a citation points at](#what-a-citation-points-at)
- [The two dates](#the-two-dates)
    - [One day in the law, two files](#one-day-in-the-law-two-files)
    - [Choosing your dates](#choosing-your-dates)
- [Caveats](#caveats)
- [Next steps](#next-steps)

## Introduction

Laws change, and so do the files that publish them. A citation that names only an article leaves the reader guessing which text you read. Citations under VLRS, the Verified Legal Reference Standard, close that gap by naming one version of the text, the bytes you read and the dates your answer depends on.

The rules themselves are in [the core of VLRS](https://checkablelaw.org/standards/vlrs/core), which is the same in every jurisdiction. An annex then maps it to one publisher's register. The Netherlands has [the first annex](https://github.com/checkablelaw/vlrs/blob/main/annexes/nl.md).

## What a citation points at

A citation starts broad and narrows down to one passage:

| Field | What it names | Example |
|---|---|---|
| `register` | The publisher's collection | `bwb`, the Dutch register of consolidated national law |
| `regulation` | One law in that register | `BWBR0005537`, the General Administrative Law Act |
| `rendition` | One version of that law, by the publisher's own label | `2012-01-20_0` |
| `unit` | The article or paragraph | `artikel` `1:1` |
| `fingerprint` | The exact file you read | `sha256:37e1a171...` |
| `span` | Where the unit starts and ends in that file, in bytes | `53684` to `63089` |

The first four tell a person where to look. The last two let a program check that they found the same text.

## The two dates

A question about what the law said involves two dates. If someone asks what the law said on 1 March 2012, you also need to know whose view of the register to use: the one from that day, or the one after later corrections. A citation can state both:

- `as_of` is the day whose law you ask about.
- `as_known_on` is the day whose view of the register you use.

### One day in the law, two files

The VLRS repository holds a real case in which the second date changes the answer. It asks for article 1:1 of the General Administrative Law Act on 1 March 2012, twice:

| `as_of` | `as_known_on` | Rendition | File fingerprint |
|---|---|---|---|
| 2012-03-01 | 2012-03-01 | `2012-01-20_0` | `sha256:37e1a171...` |
| 2012-03-01 | 2012-07-01 | `2012-01-20_1` | `sha256:07db21bd...` |

Both versions apply from 20 January 2012. The publisher's list of versions, read on 10 December 2026, says that the second replaced the first on 13 June 2012. So that list selects a different file for each of the two dates. The words of the article are the same in both.

A list read in 2026 can't show what a reader downloaded in 2012, because the publisher may have changed its dates since. That's why both citations carry [the caveat](#caveats) `windows_as_stated_now`.

To check both citations, clone the [VLRS repository](https://github.com/checkablelaw/vlrs) if you haven't already, and pass the case to `check law`:

```sh
check law vlrs/releases/0.1.0-beta.1/vectors/nl/known-on-changes-the-document.json --cache vlrs/checker/cache
```

```text
checking a test vector
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/known-on-changes-the-document.json against vector.schema.json
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/known-on-changes-the-document.json names the version checked, 0.1.0-beta.1
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/known-on-changes-the-document.json 2 citation(s): fingerprint and span re-hashed from the publisher bytes
```

The same happens with Book 7 of the Dutch Civil Code on 1 January 2024. The publisher's list, read on 23 December 2026, has two versions for that day, and [section 4.3 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#43-resolving-a-moment-to-a-rendition) picks one by the second date:

| `as_of` | `as_known_on` | Rendition |
|---|---|---|
| 2024-01-01 | 1 January to 12 February 2024 | `2024-01-01_0` |
| 2024-01-01 | 13 February 2024 or later | `2024-01-01_1` |

If your tool gets only the first date, it should ask for the second before it quotes. When both versions were shown on the second date as well, section 4.3 picks one by fixed rules, and the answer has to name the one it passed over.

### Choosing your dates

For most questions, `as_of` is the day something happened: the purchase, the decision, the accident. If you want to know what the register shows today, use today's date for `as_known_on`. If you want to know which version the register showed at an earlier time, use that day. For Dutch law, that answer rests on the dates the publisher states now.

> [!WARNING]
> These dates select a text. They don't tell you which text governs a case. Transitional rules can keep an old text alive or apply a new one to the past, and VLRS leaves that question out.

## Caveats

Sometimes the publisher's record has a limit that affects your answer. A citation carries those limits with it as caveats. You'll meet these often in Dutch law:

| Caveat | What it tells the reader |
|---|---|
| `windows_as_stated_now` | The version's dates come from the register as it stands now, and an earlier statement can't be read back |
| `not_authentic` | The text is a consolidation. The caveat names where the authentic text is published |
| `retroactive` | The version applied from a day before the register first showed it |

When you pass a citation on, pass its caveats on too. Without them, the answer claims more than the evidence supports. [Section 7 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#7-caveats) has the full list.

## Next steps

Read [how fingerprints work](fingerprints.md), or go straight to [checking a citation](checking-a-citation.md) of your own.

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon. The two versions of Book 7 were read from the publisher's list on 23 December 2026.
