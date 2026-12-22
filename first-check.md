# Your First Check

Check a real citation of Dutch law offline, break it, and watch the check fail. Then verify the same citation without our tool.

You need `check` ([Installation](installation.md)) and Git.

## Check a citation

1. Get the VLRS repository. It holds test citations and the publisher's files they cite, and takes about 116 MB on disk:

   ```sh
   git clone --depth 1 https://github.com/checkablelaw/vlrs
   ```

2. Check the citation of article 119a of Book 6 of the Dutch Civil Code:

   ```sh
   check law vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json --cache vlrs/checker/cache
   ```

   Every line starts with `ok`, and the exit code is 0:

   ```text
   checking a test vector
   ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json against vector.schema.json
   ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json names the version checked, 0.1.0-beta.1
   ok   vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
   ```

`--cache` names the folder that holds the publisher's files, so this check needs no network.

## What the citation says

Open the file. This is the part that points at the text:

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

- `rendition` is the publisher's label for this version of Book 6.
- `fingerprint` is the SHA-256 of the publisher's whole file.
- `span` says where the article sits in that file, in bytes, with a fingerprint of those bytes alone.

`check` compares the two fingerprints with the bytes. It doesn't compare the labels: with the same bytes labelled article 120, this check still passes. Read the bytes to confirm they are the article the citation names, as you do [below](#verify-it-without-our-tool).

The citation also states two dates. `as_of` is the day whose law you ask about, here 1 June 2019. `as_known_on` is the day whose view of the register counts, here 1 January 2020. [Section 4 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#4-two-dates) says why a citation needs both.

## Break it

1. Copy the citation and end its span one byte early:

   ```sh
   sed 's/361267/361266/' vlrs/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json > broken.json
   ```

2. Check the copy:

   ```sh
   check law broken.json --cache vlrs/checker/cache
   ```

   The last check fails and names the fingerprint that no longer matches. The exit code is 1:

   ```text
   checking a test vector
   ok   broken.json against vector.schema.json
   ok   broken.json names the version checked, 0.1.0-beta.1
   FAIL broken.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
       the span of sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3 is not sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b
   ```

## Verify it without our tool

The citation holds all you need to repeat the check with standard commands. On Linux, use `sha256sum` in place of `shasum -a 256`.

1. Download the file from the Dutch publisher and compute its fingerprint:

   ```sh
   curl -fsS -o book6.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml
   shasum -a 256 book6.xml
   ```

   ```text
   c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3  book6.xml
   ```

2. Cut out the article and compute the fingerprint of the span. `tail` counts from 1, so it starts at 349073, and the article is 361267 - 349072 = 12195 bytes long:

   ```sh
   tail -c +349073 book6.xml | head -c 12195 > article.xml
   shasum -a 256 article.xml
   ```

   ```text
   431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b  article.xml
   ```

Both match the citation. Open `article.xml` and confirm that it's article 119a: its first tag carries `label="Artikel 119a"`.

## If it doesn't work

| Message | Cause | Fix |
|---|---|---|
| `is not in the cache` | `check` can't find the publisher's file | Run the command from the folder that holds `vlrs`, or add `--fetch` to download the file from the publisher. A `skip` line then means the publisher has updated its list of versions since the citation was made |
| `the keyword 'maxProperties' is not implemented` | You checked the current draft of VLRS, which release 0.1.0 can't read | Use the files under `vlrs/releases/0.1.0-beta.1` |

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon.
