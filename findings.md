# Findings and CLFS

- [Introduction](#introduction)
- [From a report to a CLF](#from-a-report-to-a-clf)
- [Checking the example report](#checking-the-example-report)
- [Breaking the report](#breaking-the-report)
- [What a report leaves open](#what-a-report-leaves-open)
- [Commenting on the format](#commenting-on-the-format)
- [Next steps](#next-steps)

## Introduction

Published law contains mistakes. An article can refer to one that no longer exists, or a link can open another article than the words name. Findings is where Checkable Law will record such a fault, with the evidence, so that anyone can check it again.

With this page you can check a report on a made-up law, see what makes it fail and comment on the format.

> [!WARNING]
> You can't report a real fault yet. No intake is open, and issues on GitHub are public, so don't put a real report in one.

## From a report to a CLF

A report, a registered fault and the format each have their own name:

| Name | What it is |
|---|---|
| Submission | A private report about one fault, before anyone has reviewed it |
| CLF | Short for Checkable Law Finding: one fault that has been registered, with its own ID |
| [CLFS](https://checkablelaw.org/standards/clfs), the Checkable Law Finding Standard | The draft format for a submission |

A submission doesn't become a CLF by itself. Someone other than the reporter has to review it first. No CLF has been registered so far.

[The example finding](https://checkablelaw.org/findings/example) shows what a published finding could look like, with its files, its status and its corrections. The country and its laws are made up.

## Checking the example report

The CLFS repository holds example reports about the Harbour Act of Port Évrane, a made-up law. Article 9(2) says 'Article 3', but its link opens article 13. This page uses the report in which both editions have the wrong link.

You need Git and Python 3.10 or later. Clone the repository and go to its folder:

```sh
git clone https://github.com/checkablelaw/clfs
cd clfs
```

Then check the report on its own. The first run downloads one Python package, `jsonschema`. After that the check works offline:

```sh
check/run submission/0.2-draft/finding-submission.example.json
```

```text
valid
```

`valid` means that the report has the right form. To compare it with the law, give the folder that holds the publisher's files too:

```sh
check/run submission/0.2-draft/finding-submission.example.json submission/0.2-draft/files
```

```text
replayed
```

`replayed` means that the files, the passages, the words and the links are what the report says.

## Breaking the report

To see the check refuse a report, change what it says the law says. This copy claims that the words are 'Article 4':

```sh
sed 's/"words": "Article 3"/"words": "Article 4"/' submission/0.2-draft/finding-submission.example.json > changed.json
check/run changed.json submission/0.2-draft/files
```

The check finds other words in both files, and the exit code is 1:

```text
evidence_mismatch
/editions/0/reported/words: not the visible words
/editions/1/reported/words: not the visible words
```

[The draft](https://github.com/checkablelaw/clfs/blob/main/submission/0.2-draft/README.md#check-one-submission) lists every answer the check can give.

## What a report leaves open

A report keeps what the file shows apart from what the reporter thinks it should say. The check covers the first part only. A reviewer still has to judge:

- whether the reference is a mistake at all, or has a reason the file doesn't show
- whether the reporter named the right day, edition and article
- what the reference should have said

Two editions show two days. They don't show when the fault began, or that it was there the whole time in between.

## Commenting on the format

CLFS is a draft for comment and has no release. If a field is missing or a rule wouldn't work for the law you know, [open an issue](https://github.com/checkablelaw/clfs/issues). Describe the case with made-up law.

## Next steps

To cite the passage behind a fault, read [checking a citation](checking-a-citation.md). If your project already keeps a list of faulty references, [check its format on every push](github-actions.md).

---

Checked on 23 December 2026 with `checkablelaw/clfs` at commit `368eb68` and Python 3.13.5, on Linux, x86_64.
