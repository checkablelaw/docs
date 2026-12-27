# Your first check

- [Introduction](#introduction)
- [Writing the citation](#writing-the-citation)
- [Checking the citation](#checking-the-citation)
- [Breaking the citation](#breaking-the-citation)
- [Verifying it without Checkable CLI](#verifying-it-without-checkable-cli)
- [Troubleshooting](#troubleshooting)

## Introduction

You bought a TV in a Dutch shop on 15 June 2022, and it broke eight months later. Under article 18a of Book 7 of the Dutch Civil Code, a fault that shows within a year is presumed to have been there at delivery, with exceptions. Until 26 April 2022, that period was six months.

Check a citation of that article, break it and watch the check fail. Then repeat the check with standard commands, so you don't have to take our tool's word for it.

Before you start, [install Checkable CLI](installation.md).

## Writing the citation

Save this as `tv.json`:

```json
{
  "register": "bwb",
  "jurisdiction": "nl",
  "regulation": "BWBR0005290",
  "rendition": "2022-04-27_0",
  "unit": {
    "kind": "artikel",
    "number": "18a"
  },
  "fingerprint": "sha256:b6804df838b721ecec2209bfaafc2c73de66876214d4dbd11222f93f59c07a17",
  "span": {
    "start": 114518,
    "end": 118839,
    "fingerprint": "sha256:0d35f1a264643d6bdcf4fd2eb6aeb064e347ce9a2e78259c32ef6efad8fc388a"
  },
  "in_force": {
    "from": "2022-04-27",
    "until": "2022-06-30"
  },
  "shown": {
    "from": "2022-04-27"
  },
  "as_of": "2022-06-15",
  "as_known_on": "2026-12-23",
  "publisher_url": "https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005290/2022-04-27_0/xml/BWBR0005290_2022-04-27_0.xml",
  "caveats": [
    {
      "kind": "windows_as_stated_now",
      "manifest_read_on": "2026-12-23"
    },
    {
      "kind": "not_authentic",
      "authentic_in": ["Staatsblad", "Staatscourant", "Tractatenblad"]
    }
  ],
  "basis": "mechanical"
}
```

The citation names the text and the day in these fields:

- `regulation` and `rendition` name Book 7 and the publisher's label for one version of it.
- `fingerprint` is the SHA-256 of the whole file.
- `span` says where the article starts and ends in that file, in bytes, with a fingerprint of those bytes alone.
- `as_of` is the day whose law you ask about, here the day you bought the TV. `in_force` is the period the publisher states for this version.
- `shown` is the period in which the publisher's register shows this version. It has no `until`, because the publisher still shows it.

[Citations and dates](citations-and-dates.md) explains the second date, `as_known_on`, and the caveats. The rule behind the two dates is in [section 4 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#4-two-dates).

## Checking the citation

Pass the file to `check law`. The `--fetch` option downloads the publisher's file, about 4 MB, and keeps it in a cache on your machine:

```sh
check law tv.json --fetch
```

Both checks report `ok`, and the exit code is 0:

```text
got  https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005290/2022-04-27_0/xml/BWBR0005290_2022-04-27_0.xml
checking a citation
ok   tv.json against citation.schema.json
ok   tv.json: fingerprint and span re-hashed from the publisher bytes
integrity / document: confirmed (document digest matches)
integrity / passage: confirmed (passage digest matches)
```

The first says that the citation has the right format. The second says that the file and the article have the fingerprints the citation states.

> [!WARNING]
> This command doesn't compare the article number or the dates. If you change `as_of` to 15 June 2020, this citation still passes, although the period was six months then. Read the article, and compare `as_of` with the period the publisher states for the version. [What a check proves](what-a-check-proves.md#labels-and-dates-without-a-source) shows more examples.

## Breaking the citation

To see a check fail, copy the citation and end its span one byte early:

```sh
sed 's/118839/118838/' tv.json > broken.json
check law broken.json
```

This time you don't need `--fetch`, because the file is in the cache. The last check fails, and the exit code is 1. The message says that the bytes in the span don't have the fingerprint the citation states:

```text
checking a citation
ok   broken.json against citation.schema.json
FAIL broken.json: citation verification failed
    the span of sha256:b6804df838b721ecec2209bfaafc2c73de66876214d4dbd11222f93f59c07a17 is not sha256:0d35f1a264643d6bdcf4fd2eb6aeb064e347ce9a2e78259c32ef6efad8fc388a
integrity / document: confirmed (document digest matches)
integrity / passage: contradicted (passage digest differs)
```

CLI 0.1.0 printed `FAIL broken.json: fingerprint and span re-hashed from the publisher bytes` for the same error.

## Verifying it without Checkable CLI

You can repeat the check with commands your system already has. Start by downloading the file from the Dutch publisher and computing its fingerprint. On Linux, use `sha256sum` in place of `shasum -a 256`:

```sh
curl -fsS -o book7.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005290/2022-04-27_0/xml/BWBR0005290_2022-04-27_0.xml
shasum -a 256 book7.xml
```

```text
b6804df838b721ecec2209bfaafc2c73de66876214d4dbd11222f93f59c07a17  book7.xml
```

That is the `fingerprint` in the citation, so the publisher serves the file the citation names.

Next, cut the article out of the file. The span starts at 114518, but `tail` counts from 1, so you pass 114519. The article is 118839 - 114518 = 4321 bytes long:

```sh
tail -c +114519 book7.xml | head -c 4321 > article.xml
shasum -a 256 article.xml
```

```text
0d35f1a264643d6bdcf4fd2eb6aeb064e347ce9a2e78259c32ef6efad8fc388a  article.xml
```

That is the fingerprint of the span. Open `article.xml` and read it. Its first tag carries `label="Artikel 18a"`, and its second paragraph has the words `binnen één jaar na aflevering`, "within one year of delivery".

Try adding one line break to the end of the file without changing your copy:

```sh
(cat book7.xml; echo) | shasum -a 256
```

The file fingerprint changes even though the article stays the same.

The check doesn't tell you which day's law decides your case. Here, [article 196a of the act on transitional law](https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0002565/2022-04-27_0/xml/BWBR0002565_2022-04-27_0.xml) keeps the old rule for anything a consumer bought before 27 April 2022. That's why `as_of` is the day you bought the TV.

## Troubleshooting

If `check` reports that a file `is not in the cache`, add `--fetch` to download it from the publisher. Read the address first, because `check` downloads from any address the citation gives.

If it says that `the publisher served other bytes`, the file at that address isn't the one the citation was made from. The publisher may have replaced it, or the citation may name the wrong version.

---

Checked on 23 December 2026 with Checkable CLI 0.1.0, on Debian 13, x86_64.

On 27 December 2026 we checked `tv.json` with CLI 0.1.0 (`49dd71f`) on Debian 13, x86_64, and compared the file fingerprints before and after adding the line break. We also checked the failure message with the 0.2.0 candidate (`d08f6a6`).
