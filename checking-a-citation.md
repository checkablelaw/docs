# Checking a citation

- [Introduction](#introduction)
- [Checking your own citation](#checking-your-own-citation)
    - [Writing the citation](#writing-the-citation)
    - [Fetching the publisher's file](#fetching-the-publishers-file)
- [Checking a reference](#checking-a-reference)
- [Checking a run](#checking-a-run)
- [Checking against another version](#checking-against-another-version)
- [Next steps](#next-steps)

## Introduction

The `check law` command checks citations of law and references between provisions against [VLRS](https://checkablelaw.org/standards/vlrs). Give it one file or folder. The first line of the output says what `check` took it for.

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
  "basis": "mechanical"
}
```

The `basis` says how you arrived at the citation: `mechanical` if a program computed it, `reading` if a person or a model found it in the words.

These fields are enough for a check. If your answer depends on a day, VLRS asks for more: [the two dates](citations-and-dates.md#the-two-dates), the period the version applied (`in_force`), the period the register showed it (`shown`, where the register states one) and the caveats that apply. The [full test vector](https://github.com/checkablelaw/vlrs/blob/main/releases/0.1.0-beta.1/vectors/nl/citation-verifies.json) has them all.

To cite another article, take its fingerprints and its position from the publisher's file. This script finds article 119a by its label. It prints the fingerprint of the file, the fingerprint of the article, and the bytes where the article starts and ends:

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
```

From then on the same check works without `--fetch`. The cache lives in `~/.cache/checkable`. To keep the files with your project, name another folder with `--cache <dir>`.

## Checking a reference

Laws refer to each other, and a reference can outlive the article it points at. A VLRS reference records both ends and says what the register shows on a given day:

| Result | What the register shows |
|---|---|
| `resolved` | The version for that day prints the target |
| `resolved_at_other_date` | The target isn't printed on that day, but the register shows that it existed |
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
> For a run, `check law` checks the format of each row. It doesn't compare the rows with the publisher's files. See [what a check proves](what-a-check-proves.md#runs-are-checked-for-format).

## Checking against another version

Release 0.1.0 of Checkable CLI checks against VLRS 0.1.0-beta.1. A test vector, a fault row and `formalisation.json` can name the version they were made for, and one that names the 0.1.0-beta.2 draft fails with `names 0.1.0-beta.2, not 0.1.0-beta.1`. A citation or a reference has no field for a version.

To use the schemas in a copy of the standard instead of the built-in ones, pass its folder with `--standard <dir>`. Release 0.1.0 can't load the draft's schemas this way.

## Next steps

To use the results in a script, read about [output and exit codes](output.md). To check a repository on every push, use [GitHub Actions](github-actions.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vlrs` at commit `8bdc2ca`, on macOS, Apple silicon. The commands also ran on 23 December 2026 at commit `b856840`, on Debian 13, x86_64.
