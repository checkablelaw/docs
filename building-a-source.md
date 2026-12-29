# Building a Source

- [Introduction](#introduction)
- [Starting a Source with datasets](#starting-a-source-with-datasets)
- [Building with a locked core](#building-with-a-locked-core)
    - [Installing the core](#installing-the-core)
    - [Reusing the core offline](#reusing-the-core-offline)
    - [Recovering from a failed installation](#recovering-from-a-failed-installation)
- [Starting from the template](#starting-from-the-template)
- [Choosing how to write the reader](#choosing-how-to-write-the-reader)
- [Adding the publisher's files](#adding-the-publishers-files)
    - [Describing the editions](#describing-the-editions)
    - [Editions without an end date](#editions-without-an-end-date)
- [Describing the format in reader.conf](#describing-the-format-in-readerconf)
    - [Reading Book 6 of the Dutch Civil Code](#reading-book-6-of-the-dutch-civil-code)
    - [Marking what is repealed](#marking-what-is-repealed)
- [Writing the reader in code](#writing-the-reader-in-code)
- [Writing down the right answers](#writing-down-the-right-answers)
- [Reading each file twice](#reading-each-file-twice)
- [Stating that an article is absent](#stating-that-an-article-is-absent)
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

One program, the core, compares them. When they agree, it builds a package: the files, with an index of what the reader found in them. The Engine, Checkable Law's program for looking up law, installs that package and answers from it.

> [!NOTE]
> The Engine isn't public, so you can't install your package yourself. You can write, check and test the whole Source without it.

## Starting a Source with datasets

There are two routes to a first Source, and they don't mix. This one is new: a Source that holds one or more datasets, on source-core 0.20.0. `check source init` starts it. That command is in the pre-release CLI 0.5.0-datasets.2 and not in 0.3.0 or 0.4.0.

On `main`, and from the release after 0.5.0-datasets.2, run this on Linux in an empty folder:

```sh
check source init
check source build
```

`init` downloads [source-core 0.20.0-article-span.2](https://github.com/checkablelaw/source-template/releases/tag/v0.20.0-article-span.2) and keeps it only when it has the SHA-256 that this release's `Source.lock` names. It names the dataset after the folder, writes an invented law with its tests and [the Source check workflow](github-actions.md), and tests them. `check source install` gets the core in a clone, and `check source update` moves a Source to the release that `check` takes by default. With 0.5.0-datasets.2, or offline, unpack the release yourself and run `check source init examplia --from ../release`: then `check` downloads nothing.

Give `--from` only a release folder you trust. `check` tests that the folder agrees with itself: the binary has the SHA-256 in its `Source.lock`, and `source-check.toml` names the SHA-256 of that lock. A lock hash that matches doesn't show where the commit of the Source check workflow in `source-check.toml` comes from, because whoever made the folder wrote both. `check` compares that commit with one it holds only for 0.19.0, 0.20.0-datasets.4 and 0.20.0-article-span.2.

`Één` isn't a dataset name, and `een`, in lowercase ASCII letters, is. In a folder named `Één`, give the name yourself. With the pre-release CLI 0.5.0-datasets.2 and the unpacked release in `../release`:

```sh
check source init een --from ../release
```

It prints the 14 files it writes and the test of the dataset `een`, then these lines and a warning that the example's PDF edition isn't read:

```text
passed with source-core 0.20.0-article-span.2 (0fc2159b4f9d): the files, and every expected answer
This dataset is invented. Replace the example and its rights evidence before sharing.
Git ignores originals/. Keep downloaded files out of Git.
```

That pre-release writes no Source check workflow: [GitHub Actions](github-actions.md) says how to add it. The stable CLI 0.4.0 has no `check source init`.

source-core 0.19.0 reads no datasets, so `init` starts no Source on it.

## Building with a locked core

This is the older route: a Source from the template, without datasets, on source-core 0.19.0. CLI 0.3.0 and 0.4.0 take only this route. The rest of this page follows it.

On Linux, you can build Examplia, an invented law, without installing Rust. You need [Checkable CLI](installation.md), Git, `curl`, `sha256sum`, `tar` and `cmp`. The installation page gives the 0.4.0 download. Both 0.3.0 and 0.4.0 can build this example. In 0.4.0, run `check docs building-a-source` to read this guide offline.

Use a Source you trust. Its reader can run programs with your permissions. `Source.toml` describes the Source. `Source.lock` pins the core that reads it. The lock identifies the binary by its fingerprint. It can't tell you who approved it.

### Installing the core

1. Start in a new, empty directory outside any Cargo workspace. Get the template and the matching [source-core 0.19.0 release](https://github.com/checkablelaw/source-template/releases/tag/v0.19.0). This step needs the network unless you already have both. Check the archive before unpacking it:

    ```sh
    git clone https://github.com/checkablelaw/source-template.git examplia
    git -C examplia checkout --quiet --detach 8f621af068e5ec60d8b694c6ab180a8d04ca381c
    curl -fsSLO https://github.com/checkablelaw/source-template/releases/download/v0.19.0/source-core-0.19.0.tar.gz
    echo 'e6e852803400d5d022b8566c4dac3db3a85f602d431f3c960ad610f4a73f77f0  source-core-0.19.0.tar.gz' | sha256sum -c -
    ```

    Continue only if the checkout and download succeeded and you see `source-core-0.19.0.tar.gz: OK`.

2. This checkout has no `Source.lock`. Copy it unchanged from the verified release to the repository root. The following commands refuse to overwrite an existing regular file:

    ```sh
    tar -xzf source-core-0.19.0.tar.gz &&
    cd examplia &&
    (set -C; cat ../source-core-0.19.0/Source.lock > Source.lock) &&
    cmp Source.lock ../source-core-0.19.0/Source.lock
    ```

    Stop if any command fails. `cmp` should print nothing and exit 0. In your own repository, commit the lock with the Source. If a lock already exists, keep it and obtain the release it names. Compare the two locks before installing. Stop if they differ or you can't verify the release.

3. Run the installer from the repository root. `--from` points to the unpacked directory. The CLI reads the repository lock first, compares it with the release lock and checks the binary for your platform. With `--from` it downloads no core, and it never creates a missing lock.

    ```sh
    check source install --from ../source-core-0.19.0
    ```

    With an empty cache the result is:

    ```text
    installed source-core 0.19.0 (8f621af068e5)
    ```

### Reusing the core offline

Keep the same cache and lock. You can put the release directory away. From `examplia`, check the cached installation, test the files and expected answers, then build into a new directory:

```sh
check source install
check source test
check source build package
```

The first command prints `source-core 0.19.0 (8f621af068e5) is already installed`. The test builds a temporary package. The last command writes nine files under `package/` and reports this fingerprint of `source.json`:

```text
pin	sha256:4652423b41dd19ec7518c58aa098aef1dbf09752cf139d627b8fccea2094a216
```

> [!WARNING]
> The build passes even though the reader can't read the 2023 PDF. Its bytes match the recorded digests. You can't cite an article from that edition on the strength of this build.

For a script, use `check source build package-next --json` with a fresh destination. In CLI 0.4.0, read `warnings` even when `passed` is true. `packages` lists the paths and pins of built packages. For a single package, `pin` also appears at the top level. On failure, read `diagnostics` for the reason, the affected path when known and the recovery step.

### Recovering from a failed installation

| What happened | Safe next step |
|---|---|
| `Source.lock` is missing | Restore the committed lock from a trusted copy of this revision. For a new Source, follow [the first installation](#installing-the-core). Never invent a lock or change a digest to make it pass. |
| The cache is empty or the binary differs | Use the verified matching release and a fresh cache. Pass the same `--cache` directory to `install --from`, `test` and `build`. Keep the suspect copy for inspection. |
| The lock lacks your platform | Use a listed platform. The 0.19.0 binaries run on Linux x86_64 and Arm64. Don't add a line for another platform. |
| An input differs from the retrieval record or publisher's digest | Keep the changed file separately. Restore the exact original bytes from a trusted copy for this revision and repeat `check source test`. If you can't verify the original, stop. Leave both digests intact. |
| The output directory is occupied | Choose a new directory. Leave the existing package intact. |

`check source update` changes which core you trust. Don't use it to repair a failed check.

To compile the core at `8f621af` yourself, use Rust 1.88 or later and a C linker. If `examplia` is inside a Cargo workspace, repeat [the first step](#installing-the-core) in a new directory outside that workspace. From `examplia`, fetch the locked dependencies once while online. An empty Cargo cache lacks `toml`, even if the CLI has a core installed. The build runs offline. **Stop if the fetch or build fails.**

```sh
cargo fetch --locked --manifest-path rust/Cargo.toml &&
cargo build --release --locked --offline --manifest-path rust/Cargo.toml
```

## Starting from the template

The remaining examples use a separate revision, `a3be14e`, with `facts.json` and `reader.conf`. Don't apply those edits to a `Source.toml` checkout. For this exercise on macOS or Linux, install Git, [Rust 1.88 or later and a C linker](https://doc.rust-lang.org/book/ch01-01-installation.html). The later examples also use `curl`, Perl and `shasum`.

Start in a new, empty directory outside any Cargo workspace. **Stop if the build fails.** Only a successful build defines `core`. Keep the same terminal open to use that function in other directories.

```sh
git clone https://github.com/checkablelaw/source-template.git example-reader &&
cd example-reader &&
git checkout --quiet --detach a3be14eaa71f503477e12282522d4b8c1e8da11a &&
cargo build --release --locked --offline --manifest-path rust/Cargo.toml &&
{
    reader_dir=$PWD
    core() { "$reader_dir/rust/target/release/checkable-source" "$@"; }
}
```

This revision needs no external crates. Run the check:

```sh
core check-inputs
```

```text
ok	inputs/EX-LANTERN/EX-LANTERN_2023-01-01.pdf	own and publisher digest	not read
ok	inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml	own and publisher digest	names its edition	read twice, again by the core's own tag scan
ok	inputs/EX-LANTERN/EX-LANTERN_2025-01-01.xml	own and publisher digest	names its edition	read twice, again by the core's own tag scan
nothing is marked as repealed	EX-LANTERN 2024-01-01	check in the file that this is right, because a misspelt attribute or value gives the same
marked as repealed	EX-LANTERN 2025-01-01	1 of 8 articles and paragraphs: 2(2). Check in the file that no other is repealed, because one with another mark counts as in force
days rest on the publisher's word	EX-LANTERN 2025-01-01	in force after 2025-01-01: The register lists every edition and states the last day of each one that has ended. (inputs/PROVENANCE.md, checked on 2026-12-22)
absence rests on parts without law	EX-LANTERN 2024-01-01	{"article": "3", "paragraph": null}	1 part(s) with words: bytes 171 to 203
```

Each line that starts with `ok` is a file that passed. The other lines name something only a person can check, so the command still exits with 0. This page explains each of them where you meet it.

Then ask what article 2(1) said on a day in 2024:

```sh
core lookup EX-LANTERN 2 2024-05-01 --paragraph 1
```

```text
{
  "outcome": "found",
  "edition": "2024-01-01",
  "path": "/Article2/Para1",
  "start": 420,
  "end": 486,
  "repealed": false,
  "confirmed_by": [
    "bounds of one element or line",
    "second reading by the core's own tag scan"
  ],
  "text": "<para number=\"1\">A paper lantern holds at most two candles.</para>"
}
```

`start` is the first byte of the paragraph in the file, and `end` is the byte after its last one. Every position on this page works that way. `confirmed_by` says what else found the same place.

> [!WARNING]
> `lookup` also answers `found` when nothing confirms the place. Only the list in `confirmed_by` is shorter then.
>
> A `found` result means the text was located. Check the publisher's notice before relying on it: the provision may not yet be in force.

A lookup gives one of these outcomes. [What an answer tells you](sources.md#what-an-answer-tells-you) says what the main ones mean to someone who reads the law:

| Outcome | Meaning |
|---|---|
| `found` | The edition has the article |
| `absent_in_edition` | The edition doesn't have the article. You stated that, and two readings agree |
| `not_indexed` | The reader found no such article, but it may still be there |
| `edition_not_held` | The edition is known, but its file isn't in the Source |
| `unsupported_format` | The file is there, and the reader can't read it |
| `ambiguous_in_edition` | More than one article or paragraph fits |
| `outside_coverage` | The Source makes no claim about that day |
| `work_not_in_package` | The Source doesn't have that law |

A lookup can give three more when you ask what was [known on an earlier day](#two-editions-for-the-same-day). A damaged file gets no outcome: every command stops with exit code 1 and names the file.

You now replace the example with your own law. You write these files:

| File | What goes in it |
|---|---|
| `inputs/` | The publisher's files, their list of editions, and where you got them |
| `facts.json` | The Source, its laws and their editions |
| `reader.conf` | How to read the publisher's format, twice |
| `cases.json` | The right answers |
| `outline.json` | Articles you state to be absent |

Leave `rust/` as it is, unless you [write the reader in Rust](#writing-the-reader-in-code). From `example-reader`, make a separate copy for your law. Remove the example's files and reset the outline only in that copy:

```sh
git clone --quiet . ../my-source && (
    cd ../my-source &&
    git rm -r -- inputs/EX-LANTERN &&
    echo '{}' > outline.json
)
```

In `my-source`, the check now reports `missing_file` for each file of the example, until you describe your own in `facts.json`. Also remove the lines that start with `second.` from `reader.conf` for now. Every command except `build-package` works without them.

> [!NOTE]
> Your terminal stays in `example-reader`. Run the later `EX-LANTERN` examples there. Make your own changes in `my-source`.

## Choosing how to write the reader

There are three ways to tell the core where the articles are:

| Your publisher's format | What you write |
|---|---|
| XML in which each article is an element that holds its number | [Lines in `reader.conf`](#describing-the-format-in-readerconf) |
| Any other format, and you write Rust | [A small `main.rs`](#writing-the-reader-in-code) on top of the core |
| Any other format, and you write Python or another language | [A program that prints JSON](#writing-the-reader-in-code), named in `reader.conf` |

All rules about what a package may say are in the core, so your choice doesn't change them. You can also mix the three, for instance with settings for the articles and a program for the publisher's list.

A PDF rarely stores an article as one run of readable bytes. You can still hold PDFs and check their digests. The check then says `not read`, and a lookup answers `unsupported_format`.

## Adding the publisher's files

Put each law in its own folder under `inputs/`: the editions as the publisher serves them, and the publisher's own list of editions. Don't reformat or rename anything. Every law needs that list, because `check-inputs` stops without it.

> [!WARNING]
> Check that the publisher lets you redistribute the files before you make your repository public. Record what you found under `rights` in `facts.json`.

Give each file a row in `inputs/RETRIEVAL.tsv` with its address, the time you retrieved it, its size in bytes and its SHA-256. Try these commands in `example-reader` and compare both results with the recorded row:

```sh
wc -c inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml
shasum -a 256 inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml
```

In `my-source`, rewrite `inputs/PROVENANCE.md` for your files and `CONTRIBUTORS.md` for your repository. In `NOTICE`, keep the lines about the code and replace the ones about the example.

Your SHA-256 shows that a file hasn't changed since you retrieved it. To show that it's the file the publisher describes, you also need a digest from the publisher. Some publishers state one in their list of editions. The core compares it when it's a SHA-512.

> [!WARNING]
> If the publisher states no SHA-512, write `null` in `facts.json` and never your own digest. The check then says `own digest only`, and the package says that the publisher states none.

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
      "in_force": {"from": "2024-01-01", "until": "2025-12-31"},
      "shown": {"from": "2024-01-01"},
      "registered_at": "2024-01-01T08:00:00+00:00",
      "held": true,
      "file": {"path": "inputs/EX-TEA/EX-TEA_2024-01-01.txt", "publisher_sha512": null}
    }
  ]
}
```

`publisher_manifest` is the publisher's list, and `generated_at` is when the publisher made it. `coverage` holds the days you make a claim about. List every edition the publisher lists for those days, and give one you don't hold `"held": false`.

The Basiswettenbestand (BWB), the Dutch register of legislation, calls its list the manifest. This is where the values for an edition come from:

| `facts.json` | BWB manifest | What it says |
|---|---|---|
| `in_force` | `datum_inwerkingtreding` and `einddatum` | The days the edition was in force |
| `shown` | `zichtdatum_start` and `zichtdatum_eind` | The days the register showed it |
| `registered_at` | `tijdstip_toegevoegd` | When the register added it |
| `publisher_sha512` | `hashcode` | The publisher's digest of the file |

In `shown`, leave `until` out when the BWB writes `9999-12-31`, its date for a period without an end. [Citations and dates](citations-and-dates.md#the-two-dates) explains why a law needs both periods.

`check-inputs` compares each edition with its row in the publisher's list: the law, the edition, the days it was in force, the file's name and the digest. It doesn't compare `shown` and `registered_at`, so check those yourself.

### Editions without an end date

Some publishers state when an edition starts, but not when it ends. Then only its first day is proven, and `check-inputs` refuses a longer `coverage` as `end_not_stated`. Don't fill in an end date yourself.

What you can do depends on what the publisher says a missing end date means:

- If the publisher says that such an edition is still in force, quote that in `open_end`, next to `coverage`. The template's `facts.json` has an example. Your coverage can then run until the day in `generated_at`, and the check prints your quote as `days rest on the publisher's word`.
- If the publisher says nothing, remove `open_end` and give each edition a Source of its own, with `coverage` from and until its first day.

CELLAR, the EU's repository, is a publisher of the second kind. [The template's README](https://github.com/checkablelaw/source-template#editions-without-an-end-date) describes both cases in full.

## Describing the format in reader.conf

Each line of `reader.conf` is a key and a value. The template's own file describes the invented law:

```text
root = act
work = @id
edition = @edition
article = article in act
article.number = @number
paragraph = para in article
paragraph.number = @number
repealed = @repealed yes
other = title in act
```

`article = article in act` says that an article is an `<article>` directly inside an `<act>`. `@number` is an attribute. A comment starts with `#` and needs a line of its own. The lines that start with `list.` describe the publisher's list of editions in the same way. [The core's page](https://github.com/checkablelaw/source-template/blob/main/rust/README.md#describe-a-format-in-readerconf) lists every key.

`work` and `edition` are where the file names its own law and edition. `check-inputs` refuses a file that names another edition than `facts.json`, which catches a wrong text under the right name. Leave a line out when the file doesn't say, and the check prints `names no edition`.

`other` lists every other element that may occur. The reader refuses a file with an element you didn't list, so you notice when the publisher adds one. `other = any` accepts everything and gives up that warning.

> [!WARNING]
> `not read` in the output of `check-inputs` can also mean a mistake in your settings. Check that you only see it for files you know the reader can't read.

In `example-reader`, `core read edition inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml` prints the 2024 edition's articles and paragraphs. If you remove the `other` line from `reader.conf`, the same command prints the reason and the byte where reading stopped. Byte 171 is where `<title>` starts:

```text
{"unreadable": {"reason": "unsupported_structure", "at": 171}}
```

### Reading Book 6 of the Dutch Civil Code

Settings are enough for a real law too. From `example-reader`, make a new folder for Book 6 and download one edition and the BWB's manifest. Stop if any command fails:

```sh
mkdir ../book6 &&
cd ../book6 &&
curl -fsS -o book6.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/2019-04-01_0/xml/BWBR0005289_2019-04-01_0.xml &&
curl -fsS -o manifest.xml https://repository.officiele-overheidspublicaties.nl/bwb/BWBR0005289/manifest.xml
```

Describe both in a `reader.conf` in that folder:

```sh
(set -C; cat > reader.conf <<'CONF'
format = bwb_xml
root = toestand
work = @bwb-id
article = artikel in wettekst boek hoofdstuk titeldeel afdeling paragraaf sub-paragraaf
article.number = kop/nr | kop/label
paragraph = lid in artikel
paragraph.number = lidnr
path = @bwb-ng-variabel-deel
repealed = @status vervallen
skip = meta-data wetcitaat citaat-artikel
other = any

list.row = expression in work
list.work = @label
list.edition = @label
list.from = metadata/datum_inwerkingtreding
list.until = metadata/einddatum
list.file = manifestation/item/@label
list.sha512 = manifestation/metadata/hashcode
list.other = any

second.article = artikel
second.article.number = nr | label
second.paragraph = lid
second.paragraph.number = lidnr
second.skip = wetcitaat citaat-artikel
second.no_law = meta-data kop

article.looks_like = 9a | 9:9a
CONF
)
```

`kop/nr` is the `<nr>` inside the article's heading, `<kop>`. An article without a number, such as a closing article called `Slotartikel`, falls back to `kop/label`.

There is no `edition` line, because settings can't read the edition this file states. Its first tag has `bwb-ng-vast-deel`, which ends in `BWBR0005289/2019-04-01/0`, and the manifest writes `2019-04-01_0`. Don't use `<bwb-inputbestand>`: it names an earlier edition.

> [!WARNING]
> Without an `edition` line, only the file's name and the manifest tie a file to its edition. The check refuses two swapped files by their digests. It passes them when the digests in the manifest, `facts.json` and `RETRIEVAL.tsv` are swapped too, and a lookup then answers from the wrong edition. A [reader in code](#writing-the-reader-in-code) that returns `2019-04-01_0` from the first tag makes the check refuse that as `file_names_another_edition`.

Count the articles the core finds, then the articles and paragraphs together. Return to `example-reader` for the next examples:

```sh
edition=$(core read edition book6.xml) && {
    printf '%s\n' "$edition" | grep -o '"paragraph": null' | wc -l
    printf '%s\n' "$edition" | grep -o '"path"' | wc -l
    cd "$reader_dir"
}
```

```text
335
894
```

`read` only shows what your settings find. To check the file as well, it needs a Source with its row in `facts.json` and its own cases. In a test with five cases, `check-inputs` and `build-package` both passed, and the second reading gave the same number, start and end for all 894.

Article 260 prints paragraphs 1 to 5 twice, so a lookup of article 260(1) in that Source answers `ambiguous_in_edition` and names both.

> [!NOTE]
> We tried these settings on this edition and on ten others, from four laws. Run `check-inputs` on every edition you add: `not read` doesn't change the exit code, so look for it in the output. Other BWB files can have an `<enig-artikel>`, for a law with a single article, or paragraphs outside an article. Settings can't describe those, so they need a reader in code.

### Marking what is repealed

`repealed = @status vervallen` means that an article whose `status` is `vervallen` is repealed. When you misspell the attribute or the value, every repealed article counts as in force. The core only refuses that when a case or an outline says otherwise.

The core can't tell a mistake from a law without repealed articles. It prints one of these lines for each edition, and you compare it with the file:

| Line | What to check |
|---|---|
| `nothing is marked as repealed` | That the edition has no repealed article or paragraph |
| `marked as repealed` | That the list is complete. The line names each one |

`repealed` takes one value. A publisher that marks some articles `gone` and others `lapsed` needs a reader in code. Leave the line out when the file doesn't say what is repealed, and the package says that the status is unknown.

Add a case for a repealed article or paragraph in every edition that has one. `build-package` then refuses when the setting is wrong.

## Writing the reader in code

A reader takes a file's bytes and returns every article and paragraph with its place in those bytes, and whether it's repealed. Keep to these rules:

- Give positions in the original bytes. Don't decode, clean up or reformat the file first, because that moves everything after it.
- Say that the file is unreadable when you can't read all of it. Half a file must never pass for a whole one.
- Return the law and edition the file itself names, or nothing when it names none.
- Keep the publisher's text out of labels, paths and error messages. The checks print those, and the log of a GitHub Actions run can be public.

In Rust, copy [`rust/examples/own_reader.rs`](https://github.com/checkablelaw/source-template/blob/main/rust/examples/own_reader.rs) over `rust/src/main.rs`. It reads the template's example. Change its two functions for your format and build the core again.

In another language, name your program in `reader.conf`, in place of the lines it replaces:

```text
edition.program = python3 python/python_reader.py
list.program = python3 python/python_reader.py
parts.program = python3 python/python_reader.py
article.looks_like = 9a
```

The core runs the program with `edition`, `list` or `parts` as its last argument and the file on standard input. The program prints one JSON object. The template's `python/` folder has a working example, which needs Python 3.9 or later. To try it, copy `python/reader.conf` over `reader.conf`. [The core's page](https://github.com/checkablelaw/source-template/blob/main/rust/README.md#write-a-reader-in-python-or-another-language) gives the fields.

With a core that's already built, a reader in Python needs no Rust and no C linker. The core of this revision, `a3be14e`, has no download, so you build it once yourself. Only [the locked build](#building-with-a-locked-core) uses a released binary.

> [!WARNING]
> The core runs that program with your rights. Only run one you trust.

If you don't use the `python/` folder, remove it.

## Writing down the right answers

`cases.json` holds lookups with the answer they must give. `build-package` asks each of them and refuses when the reader answers otherwise. That only proves something when you take the answers from the publisher's file, without the reader.

Each case has a `title`, the `work`, the `article`, the day in `as_of`, the `outcome` and, when there is one, the `edition`. Add `paragraph` when it asks for one. A `found` case also states the exact `text`, its `start`, its `end` and whether it's `repealed`, or `null` when the file doesn't say:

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
  "repealed": null
}
```

This command finds the place of a text in a file without the reader. Run on the template's example, it looks like this:

```sh
perl -0777 -ne 'BEGIN { $t = shift } $n = () = /\Q$t\E/g; $s = index $_, $t; print "$n $s ", $s + length $t, "\n"' '<para number="1">A paper lantern holds at most two candles.</para>' inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml
```

```text
1 420 486
```

The first number is how often the text occurs. When it isn't 1, the command gives the place of the first one only.

Give every edition your reader can read at least one `found` case, because `build-package` refuses without one. Include a whole article, a paragraph, a letter outside ASCII and a repealed paragraph when the law has them. Add the first and the last day of an edition too, because a wrong date shows there first.

## Reading each file twice

A reader that skips an article gives no error. The package then lacks the article. A second reading that finds other places or numbers shows the mistake, so `build-package` refuses a file that was read once:

```text
no_second_reading	inputs/EX-LANTERN/EX-LANTERN_2024-01-01.xml	the articles and paragraphs have to be found again by another route than the reader. Until then, nothing can tell whether a start or end is right.
```

For XML, describe the format again in the lines that start with `second.`, as in the settings for Book 6. Separate code in the core follows them. `second.no_law` names elements nobody could ask about, such as a title. An annex, a preamble or a recital isn't one of those.

For any other format, name a program in `parts.program`. It returns every article and paragraph with its place, and everything else in the file as well. For a few short files, a list made by hand is enough. Take this file, which ends with a line break. Article 1 is bytes 0 to 21 and the annex is bytes 22 to 47:

```text
Article 1
Tea is hot.
Annex
Cups hold 7 ounces.
```

This writes `parts.sh` in a new folder for the tea example. To use it in a Source, put the script beside that Source's `reader.conf` and set `parts.program = sh parts.sh` there:

```sh
mkdir ../tea && cat > ../tea/parts.sh <<'SH'
#!/bin/sh
# The SHA-256 is that of the file: article 1, then the annex.
case $(shasum -a 256 | cut -c 1-64) in
  20ec454c81b89111ab083d51043b997c73106e0a41d17f0951cc24b3d8279921) cat <<'PARTS' ;;
{"parts": [
  {"start": 0, "end": 21, "article": "1", "paragraph": null, "no_law": false},
  {"start": 22, "end": 47, "article": null, "paragraph": null, "no_law": false}
]}
PARTS
  *) echo '{"parts": null}' ;;
esac
SH
```

`null` says that there is no second route for a file. Then run the check again:

| `check-inputs` says | What it means |
|---|---|
| `read twice` | Both readings agree on every article and paragraph the reader found |
| `read once, so no package` | There is no second reading of this file |
| `unit_differs_from_second_reading` | A number, a start or an end differs. Find out which reading is wrong |
| `1 only in the second reading` | The reader misses one. A lookup for it answers `not_indexed` |

A wrong setting in the second reading can give one line for each article and paragraph. With `second.article.number = @label`, Book 6 gives 894 lines, because that attribute says `Artikel 1` where the first reading finds `1`.

The check works in stages: damaged files, then differences with the publisher's list, then problems in the text. Run it again after each repair.

> [!WARNING]
> Two readings with the same mistake agree. In the settings for Book 6, both take the number from `<nr>`, so neither notices a wrong number there. Take the number from another place in the second reading when the file has one in the same form.

## Stating that an article is absent

A package never claims to be complete. When a lookup finds nothing, the answer is `not_indexed`: the article may still be somewhere in the file. To give the answer `absent_in_edition`, you state the absence in `outline.json`, and both readings have to support it.

For the file about tea, the outline looks like this:

```json
{"EX-TEA": {"2024-01-01": {
  "absent": [{"article": "7", "paragraph": null, "mentions": [
    {"at": [22, 47], "sha256": "594199a3348275aeeca1ffa982c79bf426b155e004ca8404f9af7d45b45e06af",
     "reason": "the annex gives a cup size and has no article 7"}
  ]}],
  "lines": [["1", null, null, 0, 21], "Annex", "Cups hold 7 ounces."]
}}}
```

`absent` lists what isn't in the edition. An entry covers one question: article 3 as a whole says nothing about article 3(1).

`lines` is the whole file, line by line, with a row in place of each article and paragraph: its article number, its paragraph number, whether it's repealed, its start and its end. A lookup that answers `not_indexed` in an edition without an outline prints the lines your reader makes. Use them as a start, then check every number against the publisher's file by another route.

> [!WARNING]
> Read the whole file yourself before you state an absence, annexes included. No command notices an annex that isn't in `inputs/`, even when the law refers to it.

`mentions` accounts for each place where the article could still be. The annex about tea contains a 7, so article 7 could be there. You read it, then record its bytes, their SHA-256 and what they hold instead. This example sends the four lines straight to `dd` without writing a file. Skip the first 22 bytes and read the next 25 (47 minus 22):

```sh
printf '%s\n' 'Article 1' 'Tea is hot.' 'Annex' 'Cups hold 7 ounces.' |
    dd bs=1 skip=22 count=25 | shasum -a 256
```

Compare the digest with `sha256` in the outline above. It should match exactly. The final line break falls outside the 25 bytes.

As long as a place is left without a mention, the answer stays `not_indexed` and `check-inputs` prints `absence not proven` with the bytes to read. Give every place its own reason, and don't quote a protected text in it. In a large law this can take hundreds of mentions.

Two lines tell a reviewer what an absence depends on:

| Line | What someone has to check |
|---|---|
| `absence rests on your reasons` | That each reason is true for the bytes it names |
| `absence rests on parts without law` | That the parts you called `no_law` hold no law |

> [!WARNING]
> Don't put an annex in `second.no_law`. An article that stands in the annex can then count as absent, and the second line names only its bytes. That line doesn't show every text either: it leaves out comments and XML instructions, for instance.

`article.looks_like` in `reader.conf` is the pattern for the number of one article: `9` stands for digits and `a` for small letters or none. Don't use a pattern that fits a range, such as `9-9`, because `5-9` then counts as one article and article 7 can wrongly count as absent.

[The core's page](https://github.com/checkablelaw/source-template/blob/main/rust/README.md#when-an-absence-counts) lists the numbers and ranges the core recognises, and the ones it misses. State an absence in the spelling the file uses.

## Two editions for the same day

A publisher can replace an edition by another one for the same days, for instance to correct a mistake. Keep both in `facts.json`, each with its own `shown`. A lookup answers from the edition that was in force on the day you ask about and shown on the day you give with `--as-known-on`:

```sh
core lookup EX-LANTERN 2 2024-05-01 --as-known-on 2023-06-01
```

```text
{
  "outcome": "not_shown"
}
```

The template's 2024 edition was first shown on 1 January 2024, so in June 2023 nobody could have read it in the register.

Without that option, a lookup takes the day the publisher made its list. Days run on Amsterdam time. A case in `cases.json` can state `as_known_on` too, and needs it for an edition that was replaced.

These outcomes only concern the day in `--as-known-on`:

| Outcome | Meaning |
|---|---|
| `not_shown` | No edition in force on the day you ask about was shown on that day |
| `outside_knowledge` | That day ends after the publisher made its list |
| `not_confirmed` | The edition was registered later, although the register was already live |

`check-inputs` refuses two editions that were in force and shown on the same days, unless the publisher withdrew one. [The template's README](https://github.com/checkablelaw/source-template#two-editions-for-the-same-day) says how to record a withdrawn edition and the moment a register went live.

## Building the package

From `example-reader`, build the package in a new folder outside the repository:

```sh
mkdir ../my-package &&
core build-package ../my-package
```

For the template's example, the first line it prints is:

```text
built source-examplia 0.1.0 in ../my-package
```

After it come the same lines for a person to check as in `check-inputs`. The folder holds the publisher's files, an index for each edition the reader can read, and `source.json`, which describes the Source.

This is also the test of your Source: the command asks every question in `cases.json` and stops with exit code 1 when an answer differs or something isn't proven.

> [!NOTE]
> The Engine comes with a separate digest check that expects each article to start with `<` and end with `>`. Articles in another format, such as plain text, fail that check, even when the Engine installs the package and answers from it.

The template also runs both commands in GitHub Actions. In `.github/workflows/ci.yml`, remove the jobs `readers` and `comparison`, which test the template itself.

## Asking for a review

Replace the template's README with one for your Source, commit your work and push it. Then [open an issue in `checkablelaw/.github`](https://github.com/checkablelaw/.github/issues) with:

- the address of your repository
- the commit to review
- the output of `check-inputs` and of `build-package`

There is no form or command to submit a Source. A package that builds shows that your files are unchanged and that your reader gives the answers you wrote down. It doesn't show that those answers are right. Someone else has to compare them with the publisher's file, and also judge what no check can:

- whether the second reading takes another route than the reader
- whether everything the file marks as repealed is marked in the package
- whether each part without law holds nothing anyone could ask about
- whether the reason in each mention is true
- whether the publisher says what you quote in `open_end`, and whether its list is complete
- whether `path` and `parents` are right, because nothing checks those

> [!WARNING]
> A Source doesn't update by itself. Nothing fetches new editions or notices a correction by the publisher. Your repository is a copy of the template, so it doesn't receive later changes to the core either.

## Next steps

To cite an article from your files, read [checking a citation](checking-a-citation.md#checking-your-own-citation). To see what a matching fingerprint does and doesn't tell you, read [what a check proves](what-a-check-proves.md).

---

Checked on 23 December 2026 with `checkablelaw/source-template` at commit `a3be14e`, Rust 1.100.1, on Debian 13, x86_64. Building the core and checking, looking up and packaging the example also ran with Rust 1.88.0, without a network or Python.

On 27 December 2026 we tested the locked build with CLI 0.3.0 and the 0.4.0 candidate on Debian 13, x86_64. We started with empty CLI caches. With Rust 1.88.0 and separate empty Cargo caches, `a3be14e` built offline and `8f621af` needed the fetch first.

On 29 December 2026 we ran `check source init een --from ../release` in a folder named `Één` with the published CLI 0.5.0-datasets.2 and source-core 0.20.0-article-span.2 on Debian 13, x86_64. With CLI 0.4.0, `check source init een` stopped with exit code 2.
