# Checking a citation

- [Introduction](#introduction)
- [Checking your own citation](#checking-your-own-citation)
    - [Writing the citation](#writing-the-citation)
    - [Fetching the publisher's file](#fetching-the-publishers-file)
- [Integrity, Fidelity and Validity](#integrity-fidelity-and-validity)
    - [Checking the wording](#checking-the-wording)
    - [Changing one claim](#changing-one-claim)
    - [Supported BWB text](#supported-bwb-text)
- [Checking a reference](#checking-a-reference)
- [Checking a run](#checking-a-run)
    - [Repeating one control](#repeating-one-control)
- [Checking against another version](#checking-against-another-version)
- [Next steps](#next-steps)

## Introduction

The `check law` command checks citations of law and references between provisions against [VLRS](https://checkablelaw.org/standards/vlrs), the Verified Legal Reference Standard. Give it one file or folder. The table describes the default check without `--source`. Download messages such as `got` go to standard error.

| You pass | `check law` checks |
|---|---|
| A citation | Its format, the fingerprint of the file and, if stated, the fingerprint of the passage |
| A reference | The same for its source, and for its target if it cites one. If it states a result, whether that follows from its dates |
| A test vector | The same for every citation or reference in it |
| `formalisation.json` or a fault row | Its format |
| A `.jsonl` file of references or fault rows | The format of each line |
| The folder of a run, a batch of checks published together | The format of every row in it |

A fault row is one entry that describes a possible problem with a reference. It isn't proof of an error in the law.

If you haven't used `check` before, start with [your first check](first-check.md).

## Checking your own citation

### Writing the citation

A citation is a small JSON file. This one cites article 119a of Book 6 of the Dutch Civil Code. Save it as `citation.json`:

```json
{
  "register": "bwb",
  "jurisdiction": "nl",
  "regulation": "BWBR0005289",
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
  },
  "publisher_url": "https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml",
  "caveats": [{"kind": "not_authentic", "authentic_in": ["Staatsblad", "Staatscourant", "Tractatenblad"]}],
  "basis": "mechanical"
}
```

`not_authentic` names the three publication series required by the [Dutch VLRS annex](https://github.com/checkablelaw/vlrs/blob/4a7c90af558b63664a274e0799860be1e298ec2a/releases/0.1.0-beta.1/annexes/nl.md). Include it for this consolidation even when you cite no date. The `basis` says how you arrived at the citation: `mechanical` if a program computed it, `reading` if a person or a model found it in the words.

These fields are enough for a check. If your answer depends on a day, VLRS asks for more: [the two dates](citations-and-dates.md#the-two-dates), the period the version applied (`in_force`), the period the register showed it (`shown`, where the register states one) and the caveats that apply. The [full test vector](https://github.com/checkablelaw/vlrs/blob/main/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json) has them all.

To cite another article, take its fingerprints and its position from the publisher's file. This script finds article 119a by its label. It prints the fingerprint of the file, the fingerprint of the article, and the bytes where the article starts and ends. It needs Python 3, which the check itself doesn't:

```sh
curl -fsS -o book6.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml
python3 - <<'PY'
import hashlib

data = open("book6.xml", "rb").read()
start = data.rindex(b"<artikel ", 0, data.index(b'label="Artikel 119a"'))
end = data.index(b"</artikel>", start) + len(b"</artikel>")

print("sha256:" + hashlib.sha256(data).hexdigest())
print("sha256:" + hashlib.sha256(data[start:end]).hexdigest())
print(start, end)
PY
```

```text
sha256:c0c5433f5c4ca92aeee2faca17d1cfdef3597d8ec7ec1036b7b03971321af8a3
sha256:431de57aef280d91267fbd297ee4745143852dc85d7ccf977df0f6bf4ec60e3b
349072 361267
```

These are the values in the citation above. For another article, change the address and the label, then read the bytes between the two positions to confirm that you have the right one.

### Fetching the publisher's file

`check` compares the citation with the publisher's file, so it needs a copy. By default it looks in a cache on your machine and stays offline. The first time you check a citation, add `--fetch` to download what the cache lacks from the `publisher_url`:

```sh
check law citation.json --fetch
```

```text
got  https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml
checking a citation
ok   citation.json against citation.schema.json
ok   citation.json: fingerprint and span re-hashed from the publisher bytes
integrity / document: confirmed (document digest matches)
integrity / passage: confirmed (passage digest matches)
```

From then on the same check works without `--fetch`. To keep the files with your project, choose a folder with `--cache <dir>`. Otherwise `check` uses `$XDG_CACHE_HOME/checkable` if set, then `$HOME/.cache/checkable`, then a temporary directory if neither variable is set.

Check that `span.fingerprint` is present before you report a match for the passage. [Without it](what-a-check-proves.md#when-the-passage-has-no-fingerprint), CLI 0.2.0 checks only the bounds. CLI 0.1.0 accepts even a passage that ends beyond the file.

> [!WARNING]
> Changing the article number or `as_of` can leave the fingerprints intact and the default check green. [Check the label and dates yourself](what-a-check-proves.md#labels-and-dates-without-a-source) or compare them with a Source below.

## Integrity, Fidelity and Validity

Article 20 of Book 6 says *echter niet bevoegd* in paragraph 2. If a quotation drops *niet* (not), the citation can still point to the right bytes. CLI 0.3.0 answers three separate questions:

| Check | What it compares |
|---|---|
| Integrity | The fingerprints in the citation against the document and the passage, separately |
| Fidelity (`--source` and `--text`) | The numbered text you show a reader against the words in the cited article |
| Validity (`--source`) | The article, paragraph, edition and [two dates](citations-and-dates.md#the-two-dates) against the package, including whether it marks the provision as current in that edition |

The checks can't decide whether a debtor may choose an option that's impossible to carry out. That depends on the facts and how the exceptions in paragraph 2 apply.

### Checking the wording

Use CLI 0.3.0, `jq` and the `citation.json` from [writing the citation](#writing-the-citation). CLI 0.2.0 doesn't accept `--source` or `--text` on `check law`.

1. Point the citation at article 20 in the edition of 1 January 2024. The byte positions below belong to that file alone. Check both fingerprints against a fresh download in an empty cache:

    ```sh
    jq '.rendition = "2024-01-01_0" | .unit.number = "20" |
        .publisher_url |= gsub("2019-04-01_0"; "2024-01-01_0") |
        .fingerprint = "sha256:ccc8cf2d9fef3b8fb66c37cfea8d929a712cf292fb96a454176649f898d5d456" |
        .span = {start:63164, end:65831, fingerprint:"sha256:da897fd40e7e63a18742b282eca8cda2c6f764196e6bd7aeffdb04077ab4ee7e"} |
        .as_of = "2024-01-01" | .as_known_on = "2026-12-24" |
        .in_force = {from:"2024-01-01", until:"2024-09-30"} |
        .shown = {from:"2024-01-01"} |
        .caveats += [{kind:"windows_as_stated_now", manifest_read_on:"2026-12-27"}]' citation.json > article20.json
    check law article20.json --fetch --cache book6-cache --json > bytes.json
    jq -r '.checks.integrity | .document.status, .passage.status' bytes.json
    ```

    Both lines should say `confirmed`. Stop if either differs.

2. Read the two paragraphs in the cached XML. For this edition, the following command prints the article. Save the words inside the two `al` elements as `quote.txt`, one line per paragraph starting with `1. ` and `2. `. Omit the heading and metadata. When checking someone else's work, use the text they showed the reader.

    ```sh
    tail -c +63165 book6-cache/blob-ccc8cf2d9fef3b8fb66c37cfea8d929a712cf292fb96a454176649f898d5d456 | head -c 2667
    ```

3. For the remaining steps you need a built BWB Source in `package/` covering this edition and the expected fingerprint of `package/source.json` from a separate record. Set `PIN` to that value, including `sha256:`.

    > [!NOTE]
    > We used `source-nl-bwb/index@5` and a publisher's list dated 25 December 2026. The package isn't part of this guide. A different list can change the date results. CLI 0.3.0 doesn't accept the `checkablelaw.source-index/0.4-trial.2` index from source-core 0.19.0.

    Run the comparison offline. Give `--source` one citation and leave out `--fetch`, `--cache` and `--standard`:

    ```sh
    check law article20.json --source package --pin "${PIN:?Set the Source pin}" --text quote.txt --json > result.json
    jq -r '.checks.fidelity["bwb-lids-v1"] | .status, .reason' result.json
    ```

    The intact quotation gives:

    ```text
    confirmed
    numbered_paragraphs_match
    ```

### Changing one claim

Make four copies, each with one change:

```sh
sed 's/echter niet bevoegd/echter bevoegd/' quote.txt > omitted.txt
jq '.unit.number = "21"' article20.json > wrong.json
jq '.as_of = "2024-10-01"' article20.json > october.json
jq '.as_known_on = "2026-12-27"' article20.json > later.json
```

Repeat the `check law` command in step 3 with each pair. Read its exit code before running `jq`. Keep the package and pin fixed. Both Integrity checks stay `confirmed` in every row.

| Citation | Text | What the check finds | Exit |
|---|---|---|---|
| `article20.json` | `quote.txt` | All requested checks agree | 0 |
| `article20.json` | `omitted.txt` | Fidelity contradicts the quotation: `number_or_text_differs` | 1 |
| `wrong.json` | `quote.txt` | The bytes belong to article 20, not 21. Validity contradicts the label. Fidelity lacks a matching article | 1 |
| `october.json` | `quote.txt` | `as_of` falls outside the stated period. The words still match | 1 |
| `later.json` | `quote.txt` | The list predates `as_known_on`. The words match, but the list can't establish what the register showed on 27 December (`outside_knowledge`) | 3 |

Read the [individual results](output.md#reading-a-citation-result) even when the command fails. A later knowledge date calls for a newer list. It doesn't show that the article disappeared.

### Supported BWB text

`bwb-lids-v1` needs a unique whole `artikel` without an XML namespace. Its `kop` contains `label` with the word `Artikel` and an `nr`. Each `lid` has a `lidnr` and one plain `al`. Numbers start at 1 and run consecutively. The comparison leaves out the heading and trailing `meta-data`.

Use UTF-8 text with a number, a full stop and whitespace at the start of each paragraph. Blank lines and spacing between words (ASCII whitespace) can vary. Keep each paragraph on one line. Order, numbers, capital letters and punctuation count.

> [!WARNING]
> A missing numbered paragraph contradicts the text. Joining the same words into one line leaves the boundaries unclear. That gives `insufficient_evidence`, as do nested XML in `al` and markup such as `*niet*`. This check can't assess a paraphrase or a translation.

## Checking a reference

Laws refer to each other, and a reference can outlive the article it points at. A VLRS reference records both ends and says what the register shows on a given day:

| Result | What the register shows |
|---|---|
| `resolved` | The version for that day prints the target |
| `resolved_at_other_date` | The register prints the target on another date, which can be earlier or later than the source |
| `dangling` | No version held prints the target or marks it as ended |
| `undetermined` | The versions held can't settle it, and the reference says why |

The [VLRS repository](https://github.com/checkablelaw/vlrs) has a case for each, so clone it if you haven't already. In this one, article 15.37 of the Environment and Planning Act, in force from 1 January 2024, refers to article 30a of the Code of Civil Procedure. The register stopped printing that article on 1 May 2023:

```sh
check law vlrs/releases/0.1.0-beta.1/vectors/nl/ended-before-source.json --cache vlrs/checker/cache
```

```text
checking a test vector
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/ended-before-source.json against vector.schema.json
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/ended-before-source.json names the version checked, 0.1.0-beta.1
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/ended-before-source.json replay 6.5 -> resolved_at_other_date ended_before_source
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/ended-before-source.json target_ended_on is the day after P ends
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/ended-before-source.json tag_check recomputed from the tag's words 'artikel 30a, derde lid, van het Wetboek van Burgerlijke Rechtsvordering'
ok   vlrs/releases/0.1.0-beta.1/vectors/nl/ended-before-source.json 1 citation(s): fingerprint and span re-hashed from the publisher bytes
ok   its fault row against fault-row.schema.json
```

The `replay` line means that `check` worked out the result again from the dates in the file and got the same answer. In the line below it, P is the standard's name for the periods in which the register printed the target.

> [!NOTE]
> A reference that no longer resolves is a lead for a reader. It doesn't establish an error in the law. [Section 6.7 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#67-what-a-resolution-does-not-say) says what else a result leaves open.

## Checking a run

If your project checks many references at once, VLRS gives the results a shared layout. `check law` needs these four files in it, and reports a missing one:

```text
formalisation.json
controls/seeded.jsonl
results/faults.jsonl
results/references.jsonl
```

Pass the folder that holds them. The VLRS repository holds a complete run on Dutch law that you can try:

```sh
check law vlrs/runs/nl
```

You get a line for each check and a total at the end:

```text
1104 row(s), 2063 check(s), 0 failure(s)
```

When a row fails, its line starts with `FAIL` and names the file and the line number. The field and the problem follow below it. To see only the failures, filter the output:

```sh
check law vlrs/runs/nl | grep -A 3 '^FAIL'
```

This run has no failures, so nothing is printed. The exit code of this pipe is that of `grep`, so don't use it to tell whether the run passed.

> [!WARNING]
> For a run, `check law` checks the format of each row. It doesn't compare the rows with the publisher's files, so a pass doesn't repeat the run. See [what a check proves](what-a-check-proves.md#runs-are-checked-for-format).

### Repeating one control

A run also holds controls: references that were broken on purpose, to see whether the method notices. You can repeat one from the publisher's files. Control `nl-ctl-seeded-23` starts from article 435 of Book 1 of the Dutch Civil Code, which refers to article 287 of the Bankruptcy Act. The control changes that number to 287zq, which doesn't exist.

You need Git, Python 3.9 or later and 290 MB of disk space. Start in an empty folder, with the VLRS repository at the commit this page was tested on:

```sh
git clone https://github.com/checkablelaw/vlrs
git -C vlrs checkout --quiet b856840
```

Save this script as `repeat_control.py` in the same folder:

```python
import hashlib
import http.client
import json
import pathlib
import re
import sys
import urllib.request
import xml.etree.ElementTree as ET

BASE = "https://repository.officiele-overheidspublicaties.nl/bwb"
FILES = pathlib.Path("publisher-files")
# All 78 editions together, from the SHA-256 that Bron recorded for each file.
REFERENCE = "sha256:c1ec103fc0fd74d2dd1b3cda333735fd6a1dfe5b8265979c382a6c5378d873bf"


def stop(reason):
    sys.exit(f"STOPPED, no result: {reason}")


def fetch(address):
    path = FILES / address.rsplit("/", 1)[1]
    if not path.exists():
        try:
            path.write_bytes(urllib.request.urlopen(f"{BASE}/{address}", timeout=120).read())
        except (OSError, http.client.HTTPException) as error:
            path.unlink(missing_ok=True)
            stop(f"can't get {address}: {error}")
    return path.read_bytes()


def parse(name, data):
    try:
        return ET.fromstring(data)
    except ET.ParseError as error:
        stop(f"{name} isn't complete XML: {error}")


FILES.mkdir(exist_ok=True)
controls = pathlib.Path("vlrs/runs/nl/controls/seeded.jsonl")
if not controls.exists():
    stop("run this in the folder that holds your clone of vlrs")
rows = controls.read_text("utf-8").splitlines()
row = json.loads(rows[22]) if len(rows) == 25 else {}
if row.get("id") != "nl-ctl-seeded-23":
    stop("line 23 isn't nl-ctl-seeded-23. Check out commit b856840")
law, day = row["target_regulation"], row["as_known_on"]
changed = row["target_unit"].removeprefix("artikel ")
original = changed.removesuffix("zq")
expected = int(re.search(r"\((\d+) renditions", row["explanation"])[1])

# The reference, in the publisher's own file.
name = f"{row['source_regulation']}_{row['source_rendition']}.xml"
source = fetch(f"{row['source_regulation']}/{row['source_rendition']}/xml/{name}")
if "sha256:" + hashlib.sha256(source).hexdigest() != row["source_fingerprint"]:
    stop(f"{name} doesn't have the fingerprint in the row")
if f"artikel={original}\"".encode() not in source[row["reference_span_start"]:row["reference_span_end"]]:
    stop(f"the reference in {name} isn't to article {original}")
print(f"{name} refers to article {original}, and the control changes it to {changed}")

# Every edition the publisher had listed on the day of the run.
editions = [
    edition for edition in parse("the publisher's list", fetch(f"{law}/manifest.xml")).findall("expression")
    if edition.findtext("metadata/tijdstip_toegevoegd")[:10] <= day
]
if len(editions) != expected:
    stop(f"the publisher lists {len(editions)} editions, and the run counted {expected}")

shown = has_original = has_changed = other_digest = 0
all_files = hashlib.sha256()
for edition in editions:
    label = edition.get("label")
    data = fetch(f"{law}/{label}/xml/{law}_{label}.xml")
    labels = {article.get("label") for article in parse(label, data).iter("artikel")}
    if hashlib.sha512(data).hexdigest() != edition.findtext("manifestation[@label='xml']/metadata/hashcode"):
        # The publisher's list states another digest for its editions up to October 2005.
        if label > "2005-10-15_0":
            stop(f"{label} doesn't have the digest in the publisher's list")
        other_digest += 1
    shown += edition.findtext("metadata/zichtdatum_start") <= day <= edition.findtext("metadata/zichtdatum_eind")
    has_original += f"Artikel {original}" in labels
    has_changed += changed.encode() in data
    all_files.update(f"{label} {hashlib.sha256(data).hexdigest()}\n".encode())

together = f"sha256:{all_files.hexdigest()}"
if together != REFERENCE:
    stop(
        f"the {len(editions)} files aren't the ones this script was written for. Together they have\n"
        f"  {together}, and that should be\n  {REFERENCE}.\n"
        "Delete publisher-files and run the script again. If it stops here again, the publisher may have changed a file."
    )
print(f"{len(editions)} editions read, {shown} of them shown on {day}")
print(f"article {original} is in {has_original}, and {changed} is in {has_changed}")
print(f"{other_digest} files have another digest than the publisher's list states")
print(f"all files together: {together}, as recorded")
if has_original != expected or has_changed or row["resolution"] != "dangling":
    sys.exit("DIFFERENT from the published row")
print("SAME as the published row: dangling")
```

Then run it. The first time, it downloads 80 files from the publisher into `publisher-files`, which takes a few minutes:

```sh
python3 repeat_control.py
```

```text
BWBR0002656_2025-07-05_0.xml refers to article 287, and the control changes it to 287zq
78 editions read, 73 of them shown on 2026-12-09
article 287 is in 78, and 287zq is in 0
11 files have another digest than the publisher's list states
all files together: sha256:c1ec103fc0fd74d2dd1b3cda333735fd6a1dfe5b8265979c382a6c5378d873bf, as recorded
SAME as the published row: dangling
```

`SAME` means that you got the result in the published row, from the publisher's files and without the program that made the run. The run read the editions through the Bron API, and looked in those the publisher showed on 9 December 2026. The script also looks in the five the publisher no longer showed on that day.

The script stops with `STOPPED, no result` and exit code 1 when a file is missing, isn't complete or differs from the one recorded for this control, even by one letter. A missing file never counts as a missing article.

> [!NOTE]
> For the 11 editions up to October 2005, the publisher's list states another digest than the files have. The script counts them and doesn't stop for that. It compares all 78 files with a second record instead: one fingerprint made from the SHA-256 that [Bron](https://bron.steddle.com) recorded for each file. Steddle runs Bron, and the run used it too. A match shows that you read the same bytes as Bron did. It doesn't explain why the publisher's digests differ.

One control says nothing about the other rows. To repeat the whole run, follow [its own instructions](https://github.com/checkablelaw/vlrs/blob/b856840/runs/nl/src/README.md).

## Checking against another version

CLI 0.3.0 supports VLRS 0.1.0-beta.1 and the 0.1.0-beta.2 draft. A test vector, a fault row and `formalisation.json` can name the version they were made for. A citation or a reference has no field for a version.

To use the schemas in a copy of the standard instead of the built-in ones, pass its folder with `--standard <dir>`. Release 0.1.0 can't load the draft's schemas this way.

## Next steps

To use the results in a script, read about [output and exit codes](output.md). To check a repository on every push, use [GitHub Actions](github-actions.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon. The commands also ran on 23 December 2026 at commit `b856840`, on Debian 13, x86_64. The control was repeated there from a new clone, with Python 3.13.5.

On 27 December 2026 we checked the citation with CLI 0.1.0 (`49dd71f`) on Debian 13, x86_64, and compared the missing fingerprint case with the 0.2.0 candidate (`d08f6a6`). We didn't repeat the download control.

We checked article 20 on 27 December 2026 with the published CLI 0.3.0 (`190a6a8`) on Debian 13, x86_64. The downloaded file matched the package copy. The package pin was `sha256:43b18b6b13bedbc18b926fa3bab589207115dcd31900d29b393019d400203c65`.
