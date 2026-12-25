# Sources

- [Introduction](#introduction)
- [What a Source holds](#what-a-source-holds)
- [What an answer tells you](#what-an-answer-tells-you)
- [What a Source doesn't tell you](#what-a-source-doesnt-tell-you)
- [What you can use today](#what-you-can-use-today)
- [Next steps](#next-steps)

## Introduction

A Source is a collection of one publisher's files of law, kept exactly as published, with the days each edition was in force. With it, a program can find an article as it stood on a given day and show where in the publisher's file it stands.

## What a Source holds

Each Source covers one publisher, such as the Dutch register of legislation. It has three parts:

- the publisher's files, byte for byte, each with a [fingerprint](fingerprints.md)
- the days on which each edition was in force, and the days on which the publisher showed it
- an index that says where every article starts and ends in each file the Source can read

The Engine is the program that installs a Source and answers questions from it. You give it an article and a day. It picks the edition that was in force, and returns the passage with the name of the edition, the place in the file and the fingerprint. That is what a [checkable citation](citations-and-dates.md) needs.

## What an answer tells you

When a program can't find an article, that doesn't mean the article doesn't exist. A Source gives each reason its own answer. These are the main ones:

| The answer | What it means |
|---|---|
| Found | The edition in force on that day has the article, and here it is. Check the publisher's notice before you rely on it: the article may not be in force yet |
| Absent | The whole edition was checked, by a program or a person, and it doesn't have the article |
| Not indexed | The article wasn't found, but its absence isn't proven. It may still be there |
| Edition not held | An edition was in force on that day, but this Source doesn't have its file |
| Outside coverage | The Source makes no claim about that day |

Only the second answer says that the article isn't there. After any of the last three, look the article up at the publisher.

## What a Source doesn't tell you

> [!WARNING]
> A Source shows what the publisher's file says. The publisher can still have made a mistake. What the text means, and whether it governs your case, is for you to judge.

A Source doesn't update itself. It holds the editions its maintainer collected, up to the day they were collected.

The files keep their publisher's terms. The licences of Checkable Law don't cover them, so read those terms before you copy a file.

## What you can use today

You can't download a Source yet, and the Engine isn't public. We're building several, and [our sources](https://checkablelaw.org/sources) says how far each one is. You can look through the one with Dutch legislation. It holds four laws, so most Dutch law isn't in it.

You can already cite a law from the publisher's own file, without a Source. [Checking a citation](checking-a-citation.md#checking-your-own-citation) shows how.

You can build a Source of your own from a template, check it and ask for a review. [Building a Source](building-a-source.md) takes you through it.

## Next steps

To see why every answer depends on two dates, read [citations and dates](citations-and-dates.md). To test how a program handles these answers, use the [Benchmark](benchmark.md).
