# Building a Source

- [Introduction](#introduction)
- [Starting from the template](#starting-from-the-template)
- [Adding the publisher's files](#adding-the-publishers-files)
    - [Checking the publisher's digest](#checking-the-publishers-digest)
    - [Describing the editions](#describing-the-editions)
- [Writing the reader](#writing-the-reader)
- [Writing down the right answers](#writing-down-the-right-answers)
- [Reading each file twice](#reading-each-file-twice)
    - [Two readings of the Dutch Civil Code](#two-readings-of-the-dutch-civil-code)
    - [Writing witness.py](#writing-witnesspy)
- [Stating that an article is absent](#stating-that-an-article-is-absent)
    - [Places where the article could still be](#places-where-the-article-could-still-be)
- [Two editions for the same day](#two-editions-for-the-same-day)
- [Building the package](#building-the-package)
- [Asking for a review](#asking-for-a-review)
- [Next steps](#next-steps)

## Introduction

With this page you can build a [Source](sources.md) for a publisher of your choice, check it and ask for a review.

You make four things:

| What you make | What it does |
|---|---|
| The files | The publisher's own bytes, with a digest of each. A digest is a [fingerprint](fingerprints.md) of a file |
| The reader | Finds every article and paragraph in a file and gives its first and last byte |
| The second reading | Finds them again by another route, so a mistake in the reader shows |
| The answers | Lookups you worked out from the publisher's file yourself, which the reader has to match |

When the second reading and the answers agree with the reader, you can build a package: the files, with an index of what the reader found in them. The Engine, Checkable Law's program for looking up law, installs that package and answers from it.

> [!NOTE]
> The Engine isn't public, so you can't install your package yourself. You can write, check and test the whole Source without it.

You need Git, a GitHub account and Python 3.9 or later. The template's own commands use no network and no other packages.

## Starting from the template

[The Source template](https://github.com/checkablelaw/source-template) is a small, complete Source for an invented law from an invented country. Open it on GitHub, choose 'Use this template' and clone your new repository. Run every `source.py` command on this page in its folder.

Start with the check, to see what a Source without problems looks like:

```sh
python3 source.py check-inputs
```

```text
ok	inputs/EX-LANTERN/EX-LANTERN_2023-01-01.pdf	own and publisher digest	not read
ok	inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml	own and publisher digest	names its edition	read twice
ok	inputs/EX-LANTERN/EX-LANTERN_2025-01-01.xml	own and publisher digest	names its edition	read twice
```

Then ask what article 2(1) said on a day in 2024:

```sh
python3 source.py lookup EX-LANTERN 2 2024-05-01 --paragraph 1
```

```text
{
  "outcome": "found",
  "edition": "2024-01-01",
  "path": "/Article2/Para1",
  "start": 420,
  "end": 486,
  "repealed": false,
  "text": "<para number=\"1\">A paper lantern holds at most two candles.</para>"
}
```

`start` is the first byte of the paragraph in the file, and `end` is the byte after its last one. Every position on this page works that way.

A lookup gives one of these outcomes. [What an answer tells you](sources.md#what-an-answer-tells-you) says what the main ones mean to someone who reads the law:

| Outcome | Meaning |
|---|---|
| `found` | The edition has the article |
| `absent_in_edition` | The edition doesn't have the article. You stated that, and two readings agree |
| `not_indexed` | The reader found no such article, but it may still be there |
| `edition_not_held` | The edition is known, but its file isn't in the Source |
| `unsupported_format` | The file is there, and the reader can't read it |
| `ambiguous_in_edition` | More than one article fits |
| `outside_coverage` | The Source makes no claim about that day |
| `work_not_in_package` | The Source doesn't have that law |

A lookup can give three more when you ask what was [known on an earlier day](#two-editions-for-the-same-day). A damaged file gets no outcome: every command stops with exit code 1 and names the file.

You now replace the example with your own law. You write these files:

| File | What goes in it |
|---|---|
| `inputs/` | The publisher's files, their list of editions, and where you got them |
| `facts.json` | The Source, its laws and their editions |
| `reader.py` | The reader |
| `cases.json` | The right answers |
| `outline.json` | Articles you state to be absent |
| `witness.py` | The second reading |

Each reader has its own test: `tests/test_reader.py` and `tests/test_witness.py`. Leave `source.py` and `tests/test_source.py` as they are.

Remove the parts of the example that you replace later:

```sh
rm -r inputs/EX-LANTERN
rm witness.py tests/test_witness.py
echo '{}' > outline.json
```

The check now reports `missing_file` for each file of the example, until you describe your own in `facts.json`. Every command except `build-package` works without `witness.py`.

> [!NOTE]
> Later commands on this page that name `EX-LANTERN` use the template's example. Run those in a second, unchanged copy of the template.

## Adding the publisher's files

Put each law in its own folder under `inputs/`: the editions as the publisher serves them, and the publisher's own list of editions. Don't reformat or rename anything. Every law needs that list, because `check-inputs` stops without it.

> [!WARNING]
> Check that the publisher lets you redistribute the files before you make your repository public. Record what you found under `rights` in `facts.json`.

Give each file a row in `inputs/RETRIEVAL.tsv` with its address, the time you retrieved it, its size (`wc -c <file>`) and its SHA-256 (`shasum -a 256 <file>`). Then rewrite `inputs/PROVENANCE.md` for your files and `CONTRIBUTORS.md` for your repository. In `NOTICE`, keep the lines about the code and replace the ones about the example.

### Checking the publisher's digest

Your SHA-256 shows that a file hasn't changed since you retrieved it. To show that it's the file the publisher describes, you also need a digest from the publisher.

The Basiswettenbestand (BWB), the Dutch register of legislation, gives one. Its list for each law, the manifest, states the SHA-512 of every edition. Run this in an empty folder to compare one edition of Book 6 of the Dutch Civil Code with it:

```sh
curl -fsS -o book6.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml
curl -fsS -o manifest.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/manifest.xml
python3 - <<'PY'
import hashlib
import xml.etree.ElementTree as ET

edition = ET.parse("manifest.xml").find("expression[@label='2019-04-01_0']")
stated = edition.findtext("manifestation[@label='xml']/metadata/hashcode")
own = hashlib.sha512(open("book6.xml", "rb").read()).hexdigest()

print("in force", edition.findtext("metadata/datum_inwerkingtreding"), "to", edition.findtext("metadata/einddatum"))
print("same SHA-512:", own == stated)
PY
```

```text
in force 2019-04-01 to 2019-07-20
same SHA-512: True
```

In your Source, `read_publisher_list(data)` in `reader.py` returns the rows of the publisher's list. The template's version reads only the example's invented `manifest.xml`, so replace it when your publisher's list looks different. Return what each row states and nothing you worked out yourself. `check-inputs` compares each row with `facts.json`: the law, the edition, the days it was in force, the file's name and the digest.

> [!WARNING]
> If the publisher states no SHA-512, write `null` in `facts.json` and never your own digest. You can still check and look things up, but `build-package` refuses: the package format can't yet say that a publisher states none.

Without a publisher's digest, only the file's name ties it to its edition. `check-inputs` then refuses a file when its name fits more than one edition in the list or more than one file in `inputs/`. A list that also gives the folders can tell them apart.

Neither digest shows that the text is correct law.

### Describing the editions

`facts.json` gives the Source's name, jurisdiction, language and rights, and has one entry for each law with all its editions. Keep the template's fields and change their values. An entry for a law with one edition looks like this:

```json
{
  "work": "EX-TEA",
  "title": "Tea Act (invented)",
  "publisher_manifest": {
    "path": "inputs/EX-TEA/manifest.xml",
    "url": "https://law.example.invalid/EX-TEA/manifest.xml",
    "generated_at": "2026-12-01T09:00:00+00:00",
    "retrieved": "2026-12-02"
  },
  "coverage": {"from": "2024-01-01", "until": "2025-12-31"},
  "editions": [
    {
      "edition": "2024-01-01",
      "publication_status": "consolidation",
      "in_force": {"from": "2024-01-01"},
      "shown": {"from": "2024-01-01"},
      "registered_at": "2024-01-01T08:00:00+00:00",
      "held": true,
      "file": {"path": "inputs/EX-TEA/EX-TEA_2024-01-01.txt", "publisher_sha512": "<the publisher's digest>"}
    }
  ]
}
```

`publisher_manifest` is the publisher's list, and `coverage` holds the days you make a claim about. List every edition the publisher lists for those days. Give one you don't hold `"held": false`.

This is where the values for an edition come from in the BWB's manifest:

| `facts.json` | BWB manifest | What it says |
|---|---|---|
| `in_force` | `datum_inwerkingtreding` and `einddatum` | The days the edition was in force |
| `shown` | `zichtdatum_start` and `zichtdatum_eind` | The days the register showed it |
| `registered_at` | `tijdstip_toegevoegd` | When the register added it |
| `publisher_sha512` | `hashcode` | The publisher's digest of the file |

The BWB writes `9999-12-31` for a period without an end. In `facts.json` you leave `until` out instead. [Citations and dates](citations-and-dates.md#the-two-dates) explains why a law needs both periods.

The check doesn't compare `shown` and `registered_at` with the publisher's list, so check those yourself.

## Writing the reader

`read(data)` in `reader.py` takes a file's bytes and returns every article and paragraph with its place in those bytes, and whether it's repealed. The template's reader handles one invented XML format. Replace it, and its test, with one for your publisher's format.

Keep to these rules:

- Give positions in the original bytes. Don't decode, clean up or reformat the file first, because that moves everything after it.
- Raise `Unreadable` when you can't read the whole file. Half a file must never pass for a whole one.
- Return the law and edition the file itself names, or `None` when it names none. `check-inputs` refuses a file that names another edition than `facts.json`.
- Keep the publisher's text out of labels, paths and error messages. The checks print those, and the log of a GitHub Actions run can be public.

You can hold a file your reader can't read, such as a PDF. The check then says `not read` and a lookup answers `unsupported_format`. A PDF rarely stores an article as one run of readable bytes.

> [!WARNING]
> `not read` can also mean a mistake in your reader. Check that you only see it for files you know the reader can't read.

To see what your reader makes of a file, look up an article that doesn't exist. In an edition without an outline, the answer `not_indexed` comes with the file line by line and a row for each article and paragraph.

If the reader loads another file from `inputs/`, do that inside `read` or `read_publisher_list`. When loading a damaged file fails on import, every command stops without naming that file as damaged.

## Writing down the right answers

`cases.json` holds lookups with the answer they must give. `build-package` and the tests refuse a reader that answers otherwise. That only proves something when you take the answers from the publisher's file, without the reader.

Each case has a `title`, the `work`, the `article`, the day in `as_of`, the `outcome` and, when there is one, the `edition`. Add `paragraph` when it asks for one. A `found` case also states the exact `text`, its `start`, its `end` and whether it's `repealed`:

```json
{
  "title": "Article 1 on the first day of the edition",
  "work": "EX-TEA",
  "article": "1",
  "as_of": "2024-01-01",
  "outcome": "found",
  "edition": "2024-01-01",
  "text": "Article 1\nTea is hot.",
  "start": 0,
  "end": 21,
  "repealed": false
}
```

This command finds the place of a text in a file. Run on the template's example, it looks like this:

```sh
python3 -c 'import sys; d = open(sys.argv[1], "rb").read(); t = sys.argv[2].encode(); print(d.count(t), d.find(t), d.find(t) + len(t))' inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml '<para number="1">A paper lantern holds at most two candles.</para>'
```

```text
1 420 486
```

The first number is how often the text occurs. When it isn't 1, the command gives the place of the first one only. Pass a text of several lines as `"$(printf 'Article 1\nTea is hot.')"`.

Give every edition your reader can read at least one `found` case. Also add a case for an article that isn't there, with the outcome `not_indexed` or `absent_in_edition`, because the tests fail without one. Include a whole article, a paragraph, a letter outside ASCII and a repealed paragraph when the law has them. Add the first and the last day of an edition too, because a wrong date shows there first.

## Reading each file twice

A reader that skips an article, or ends it one byte early, gives no error. The package then lacks the article or holds a cut-off text. A second reading that finds other places or numbers shows the mistake. That's why `build-package` refuses an edition your reader can read until `witness.py` reads it too.

The second reading only proves something when it takes another route: another parser, numbers from another place in the file, the publisher's table of contents or a list made by hand.

### Two readings of the Dutch Civil Code

The BWB prints each article's number twice: in the heading, as `<nr>` inside `<kop>`, and in the `label` attribute of `<artikel>`. That gives two routes. Run this in the folder that holds `book6.xml`. It reads all of Book 6 both ways, then repeats the comparison with a reader that ends each article one byte early:

```sh
python3 - <<'PY'
import re
from xml.parsers import expat

data = open("book6.xml", "rb").read()


def reader(data):
    """An XML parser that takes each number from <kop><nr>."""
    found, opened = [], []
    parser = expat.ParserCreate()

    def start(name, attributes):
        opened.append([name, parser.CurrentByteIndex, ""])

    def text(words):
        if [name for name, _, _ in opened[-3:]] == ["artikel", "kop", "nr"]:
            opened[-3][2] += words

    def end(name):
        _, begin, number = opened.pop()
        if name == "artikel":
            found.append((number.strip(), begin, data.index(b">", parser.CurrentByteIndex) + 1))

    parser.StartElementHandler = start
    parser.CharacterDataHandler = text
    parser.EndElementHandler = end
    parser.Parse(data, True)
    return set(found)


def second_reading(data):
    """A text search that takes each number from the label attribute."""
    found = set()
    for tag in re.finditer(rb'<artikel [^>]*?label="Artikel ([^"]+)"[^>]*>', data):
        end = data.index(b"</artikel>", tag.end()) + len(b"</artikel>")
        found.add((tag[1].decode(), tag.start(), end))
    return found


one, two = reader(data), second_reading(data)
print(len(one), "articles in the reader,", len(two), "in the second reading,", len(one & two), "the same")

short = {(number, start, end - 1) for number, start, end in one}
print(len(short & two), "the same when the reader ends each article one byte early")
PY
```

```text
335 articles in the reader, 335 in the second reading, 335 the same
0 the same when the reader ends each article one byte early
```

Both readings trust the publisher's `<artikel>` elements, so neither notices an article that the publisher marked up as something else. They also cover articles only, and a Source has to find the paragraphs too. For those the BWB gives a number in `<lidnr>` and in the path in `bwb-ng-variabel-deel`. In this file the two differ for 10 of the 559 paragraphs, all in article 260. That article prints paragraphs 1 to 5 twice, and the path tells them apart with `_1` and `_2`. A reader that uses only `<lidnr>` finds two paragraphs with the same number there, so a lookup of article 260(1) has to say that more than one fits. Where two routes write a number differently, find out why before you make them agree.

### Writing witness.py

`witness.py` holds three things: the class `Part`, the pattern `ARTICLE` for what an article number looks like, and the function `parts(data)`. That function returns every article and paragraph with its place, and everything else in the file as well. Set `no_law` on a part only when nobody could ask about it, such as markup or a title. An annex, a preamble or a recital is a part without `no_law`.

For a few short files, a list made by hand is enough. Take this file, which ends with a line break. Article 1 is bytes 0 to 21 and the annex is bytes 22 to 47:

```text
Article 1
Tea is hot.
Annex
Cups hold 7 ounces.
```

A reader for this file returns article 1 and leaves the annex out. The file names no law or edition, so `read` returns `None` for both and the check prints `names no edition`.

This command writes a `witness.py` for it:

```sh
cat > witness.py <<'PY'
import hashlib
import re
from typing import NamedTuple, Optional


class Part(NamedTuple):
    start: int
    end: int
    article: Optional[str] = None
    paragraph: Optional[str] = None
    no_law: bool = False


ARTICLE = re.compile("[0-9]+")
BY_HAND = {
    # SHA-256 of the file: article 1, then the annex
    "20ec454c81b89111ab083d51043b997c73106e0a41d17f0951cc24b3d8279921": [Part(0, 21, "1"), Part(22, 47)],
}


def parts(data):
    return BY_HAND.get(hashlib.sha256(data).hexdigest())
PY
```

For more or longer files, write a second parser. [The template's `witness.py`](https://github.com/checkablelaw/source-template/blob/main/witness.py) is one: it searches with regular expressions, because the template's reader uses an XML parser. Return `None` for a file you have no second route for.

Write a `tests/test_witness.py` that checks the place of every part and that a file you have no route for gives `None`. The template's own test, which you removed, is an example: `git show HEAD:tests/test_witness.py`. If you've committed since, find it in the template on GitHub. Then run the check again:

| `check-inputs` says | What it means |
|---|---|
| `read twice` | Both readings agree on every article and paragraph the reader found |
| `read once, so no package` | `witness.py` is missing or returned `None` for this file |
| `unit_differs_from_second_reading` | A number, a start or an end differs. Find out which reading is wrong |
| `1 only in the second reading` | The reader misses one. A lookup for it answers `not_indexed` |

The check also refuses any text other than white space that the second reading passes over, and an article that it finds more often than the reader does.

When `witness.py` stops with an error, repair that first. The check shows other findings about the text only afterwards. It works in stages: damaged files, then differences with the publisher's list, then problems in the text. Run it again after each repair.

> [!WARNING]
> The tests notice a `witness.py` that calls `read`. They don't notice one that uses another function from `reader.py` or copies its rules. Such a second reading repeats the reader's mistakes.

## Stating that an article is absent

A package never claims to be complete. When a lookup finds nothing, the answer is `not_indexed`: the article may still be somewhere in the file. To give the answer `absent_in_edition`, you state the absence in `outline.json`, and both readings have to support it.

`outline.json` holds an object for each law, with an outline for each edition:

```json
{"EX-LANTERN": {"2024-01-01": {"absent": [], "lines": []}}}
```

`absent` lists what isn't in the edition. An entry covers one question: article 3 as a whole says nothing about article 3(1).

```json
"absent": [{"article": "3", "paragraph": null}, {"article": "2", "paragraph": "2"}]
```

`lines` is the whole file, line by line, with a row in place of each article and paragraph: its article number, its paragraph number, whether it's repealed, its start and its end. `["2", "1", false, 420, 486]` is article 2(1), and `["2", null, false, 395, 499]` is article 2 as a whole. Text on one line in the file is split where a row goes in, but not at the end of an article with paragraphs: `</article></act>` stays one line. [The template's outline](https://github.com/checkablelaw/source-template/blob/main/outline.json) has two complete ones.

A lookup that answers `not_indexed` in an edition without an outline prints the lines your reader makes. Use them as a start, then check every number against the publisher's file by another route. A wrong end that you copy from your reader stays wrong.

> [!WARNING]
> Read the whole file yourself before you state an absence, annexes included. `check-inputs` refuses an entry that either reading did find.

### Places where the article could still be

An absence only counts when nothing is left where the article could be. Otherwise the answer stays `not_indexed`, and `check-inputs` prints `absence not proven` with the places to read:

- text your reader left out, such as an annex
- for an article, any part inside another article that `witness.py` returns without a number, such as a list
- for a paragraph, the text of its article outside the paragraphs, so all of an article without paragraphs
- markup, titles and other parts without law where the number occurs
- an article or paragraph whose number could cover several, such as `5-9`, `7 and 8` or `5 ff.`
- a file in `RETRIEVAL.tsv` that belongs to no edition in `facts.json`, such as an annex the publisher keeps apart

`ARTICLE` in `witness.py` is the pattern for the number of one article. Make sure a range doesn't fit it: a pattern such as `.+` takes `5-9` for one article, and then article 7 can wrongly count as absent.

In the file about tea, article 7 could still be in the annex, which contains a 7. Read the annex, then record its bytes, their SHA-256 and what they hold instead:

```json
"absent": [{"article": "7", "paragraph": null, "mentions": [
  {"at": [22, 47], "sha256": "594199a3348275aeeca1ffa982c79bf426b155e004ca8404f9af7d45b45e06af",
   "reason": "the annex gives a cup size and has no article 7"}
]}]
```

This command gives the SHA-256 of those bytes. Here `skip` is the start and `count` is the end minus the start:

```sh
dd bs=1 skip=22 count=25 if=<file> 2>/dev/null | shasum -a 256
```

For a separate file, read all of it. Then add a mention with its path in `file` instead of `at`, and its SHA-256 from `RETRIEVAL.tsv`:

```json
{"file": "inputs/<law>/annex.xml", "sha256": "<its SHA-256>", "reason": "the annex lists tide times and has no articles"}
```

No command notices an annex that isn't in `inputs/`, even when the law refers to it. Check whether the publisher keeps annexes apart before you state an absence.

Give every place its own mention and its own reason. A reason that you copy to another entry proves neither. Don't quote a protected text in it. The absence is unproven again when a place changes, is missing or doesn't belong there.

No check can tell whether a reason is true. `check-inputs` therefore prints `absence rests on your reasons` with the bytes a reviewer has to read. This line and `absence not proven` are warnings, so `check-inputs` still exits with 0. The mentions stay in your repository: the package only says that the article is absent.

The search for a number ignores capitals, leading zeros and a space between a digit and a letter. It misses any other spelling: `7-a` doesn't count for 7a, and `L. 121-1` doesn't count for L121-1. State an absence in the spelling the file uses.

## Two editions for the same day

A publisher can replace an edition by another one for the same days, for instance to correct a mistake. Keep both in `facts.json`, each with its own `shown`. A lookup answers from the edition that was in force on the day you ask about and shown on the day you give with `--as-known-on`:

```sh
python3 source.py lookup EX-LANTERN 2 2024-05-01 --as-known-on 2023-06-01
```

```text
{
  "outcome": "not_shown"
}
```

The template's 2024 edition was first shown on 1 January 2024, so in June 2023 nobody could have read it in the register.

Without that option it takes the day the publisher made its list. Days run on Amsterdam time. A case in `cases.json` can state `as_known_on` too, and needs it for an edition that was replaced.

These outcomes only concern the day in `--as-known-on`:

| Outcome | Meaning |
|---|---|
| `not_shown` | No edition in force on the day you ask about was shown on that day |
| `outside_knowledge` | That day ends after the publisher made its list |
| `not_confirmed` | The edition was registered later, although the register was already live |

A register is live from the moment the publisher adds each edition on publication. If you know that moment, state it for the law in `facts.json` as `register_live_from`, and how you know it as `register_live_from_basis`: `publisher_stated` or `inferred_from_register`. Without it, a lookup never answers `not_confirmed`.

`check-inputs` refuses two editions that were in force and shown on the same days, unless the publisher withdrew one. Give a withdrawn edition `"held": false` and a `withdrawn` object:

```json
"withdrawn": {"how": "item_deleted", "last_seen_generated_at": "2026-11-01T09:00:00+00:00"}
```

`last_seen_generated_at` is the date of the last list that showed the edition as live, or `null` when you never saw one. `how` takes one of three values:

| `how` | When |
|---|---|
| `removed_from_manifest` | The edition is gone from the publisher's list, so nothing checks its days |
| `item_deleted` | The list still has the edition, marked as deleted |
| `deleted_unseen` | It was already deleted in the first list you saw. `last_seen_generated_at` is `null` |

On days when a withdrawn edition and another one were both shown, `lookup` stops and names them. Only the Engine can weigh a withdrawn edition.

Also give an edition `"held": false` while no question can reach it, for instance because the publisher shows it only after the date of its list. It can't have a `found` case, and `build-package` refuses a readable edition without one.

## Building the package

First run the tests. They cover your cases, damaged files and the package:

```sh
python3 -m unittest discover tests
```

Then build the package in an empty folder outside your repository:

```sh
mkdir ../my-package
python3 source.py build-package ../my-package
```

For the template's example, that prints:

```text
built source-examplia 0.1.0 in ../my-package
```

The folder holds the publisher's files, an index for each edition the reader can read, and `source.json`, which describes the Source.

`build-package` refuses when something isn't proven. Without a second reading, for instance, it stops with exit code 1:

```text
no_second_reading	inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml	witness.py has to find the articles and paragraphs again without reader.py. Until it does, nothing can tell whether a start or end is right.
```

> [!NOTE]
> The Engine comes with a separate digest check that expects each article to start with `<` and end with `>`. Articles in another format, such as plain text, fail that check, even when the Engine installs the package and answers from it.

## Asking for a review

Replace the template's README with one for your Source, commit your work and push it. Then [open an issue in `checkablelaw/.github`](https://github.com/checkablelaw/.github/issues) with:

- the address of your repository
- the commit to review
- the output of `check-inputs` and of the tests

There is no form or command to submit a Source. Passing tests don't prove that your answers are right. They show that your files are unchanged and that your reader gives the answers you wrote down. Someone else has to compare your answers with the publisher's file, and also judge what no check can:

- whether `witness.py` takes another route than `reader.py`
- whether each part with `no_law` holds nothing anyone could ask about
- whether the reason in each mention is true
- whether `repealed` is right where no case or outline covers it, and `path` and `parents` everywhere

> [!WARNING]
> A Source doesn't update by itself. Nothing fetches new editions or notices a correction by the publisher. Your repository is a copy of the template, so it doesn't receive later changes to that either.

## Next steps

To cite an article from your files, read [checking a citation](checking-a-citation.md#checking-your-own-citation). To see what a matching fingerprint does and doesn't tell you, read [what a check proves](what-a-check-proves.md).

---

Checked on 23 December 2026 with `checkablelaw/source-template` at commit `7ce6859`, Python 3.15.2 and 3.9.6, on macOS, Apple silicon. The commands on the template's own example and the separate annex also ran at commit `cf9f8a0`, on Debian 13, x86_64.
