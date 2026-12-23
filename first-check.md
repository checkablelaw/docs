# Your first check

- [Introduction](#introduction)
- [Checking a citation](#checking-a-citation)
- [Reading the citation](#reading-the-citation)
- [Breaking the citation](#breaking-the-citation)
- [Verifying it without Checkable CLI](#verifying-it-without-checkable-cli)
- [Troubleshooting](#troubleshooting)

## Introduction

Check a real citation of Dutch law, break it and watch the check fail. Then verify the same citation with standard commands, so you don't have to take our tool's word for it.

Before you start, [install Checkable CLI](installation.md) and make sure you have [Git](installation.md#what-you-need).

## Checking a citation

The VLRS repository holds test citations together with the publisher's files they cite. Clone it to get both. It takes about 116 MB on disk:

```sh
git clone --depth 1 https://github.com/checkablelaw/vlrs
```

One of those files cites article 119a of Book 6 of the Dutch Civil Code. To check it, pass the file to `check law`. The `--cache` option names the folder that holds the publisher's files, so the check runs offline:

```sh
check law vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json --cache vlrs/checker/cache
```

All three checks report `ok`, and the exit code is 0:

```text
checking a test vector
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json against vector.schema.json
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json names the version checked, 0.1.0-beta.1
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
```

## Reading the citation

The last of those checks compared the citation with the publisher's file. The JSON file you passed is a test vector, a case with its expected answer, and it holds the citation under `expected.citation`. These are the fields the check needed:

```json
"rendition": "2019-04-01_0",
"unit": {
    "kind": "artikel",
    "number": "119a"
},
"fingerprint": "sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3",
"span": {
    "start": 349072,
    "end": 361267,
    "fingerprint": "sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b"
}
```

The `rendition` is the publisher's label for this version of Book 6, and `fingerprint` is the SHA-256 of the whole file. The `span` says where the article starts and ends in that file, in bytes, with a fingerprint of those bytes alone.

The citation also states two dates. The `as_of` date is the day whose law you ask about, here 1 June 2019. The `as_known_on` date is the day whose view of the register counts, here 1 January 2020. [Section 4 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#4-two-dates) explains why a citation needs both.

> [!WARNING]
> `check` compares fingerprints with bytes. It doesn't compare the article number or the dates. If you change the number to 120, or `as_of` to 1 June 2025, this citation still passes. Read the bytes to confirm that they are the article the citation names, and compare `as_of` with the period the publisher states for that version. [What a check proves](what-a-check-proves.md#labels-and-dates-are-not-checked) shows both examples.

## Breaking the citation

To see a check fail, copy the citation and end its span one byte early:

```sh
sed 's/361267/361266/' vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json > broken.json
```

Now check the copy:

```sh
check law broken.json --cache vlrs/checker/cache
```

This time the last check fails, and the exit code is 1. The message says that the bytes in the span no longer have the fingerprint the citation states:

```text
checking a test vector
ok   broken.json against vector.schema.json
ok   broken.json names the version checked, 0.1.0-beta.1
FAIL broken.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
    the span of sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3 is not sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b
```

## Verifying it without Checkable CLI

You can repeat the check with commands your system already has. Start by downloading the file from the Dutch publisher and computing its fingerprint. On Linux, use `sha256sum` in place of `shasum -a 256`:

```sh
curl -fsS -o book6.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml
shasum -a 256 book6.xml
```

```text
c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3  book6.xml
```

That is the `fingerprint` in the citation, so the publisher serves the file the citation names. The offline check couldn't show that, because it read [the copy in the VLRS repository](what-a-check-proves.md#an-offline-check-doesnt-show-the-origin).

Next, cut the article out of the file. The span starts at 349072, but `tail` counts from 1, so you pass 349073. The article is 361267 - 349072 = 12195 bytes long:

```sh
tail -c +349073 book6.xml | head -c 12195 > article.xml
shasum -a 256 article.xml
```

```text
431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b  article.xml
```

That is the fingerprint of the span. Finally, open `article.xml` and read it. Its first tag carries `label="Artikel 119a"`, so these bytes are the article the citation names.

## Troubleshooting

If `check` reports that a file `is not in the cache`, it can't find the publisher's file. Run the command from the folder that holds `vlrs`, or add `--fetch` to download the file from the publisher. With `--fetch`, a `skip` line means that the publisher has updated its list of versions since the citation was made.

If you see `names 0.1.0-beta.2, not 0.1.0-beta.1` or `the keyword 'maxProperties' is not implemented`, you're checking the current draft of VLRS, which release 0.1.0 doesn't support. Use the files under `vlrs/releases/0.1.0-beta.1`.

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon. The checks before "Verifying it without Checkable CLI" also ran on Ubuntu 24.04, x86_64. The changed number and date were checked on 23 December 2026 at commit `e78a71b`, on Debian 13, x86_64.
