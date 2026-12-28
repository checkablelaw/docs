# GitHub Actions

- [Introduction](#introduction)
- [Adding the workflow](#adding-the-workflow)
- [Failing the build](#failing-the-build)
- [Choosing the folder](#choosing-the-folder)
- [Running it locally](#running-it-locally)
- [Using your own fault file](#using-your-own-fault-file)
- [Next steps](#next-steps)

## Introduction

If you maintain a Source, use the [Source check workflow](https://github.com/checkablelaw/actions/tree/bb88f96a3a85c5c8cc0f559b3ac22f5442948e7b/source-check). It builds each package with the CLI pinned in its [`cli.json`](https://github.com/checkablelaw/actions/blob/bb88f96a3a85c5c8cc0f559b3ac22f5442948e7b/source-check/cli.json) and the core in `Source.lock`. To add it, save [`caller.yml`](https://github.com/checkablelaw/actions/blob/bb88f96a3a85c5c8cc0f559b3ac22f5442948e7b/source-check/caller.yml) as `.github/workflows/source-check.yml` with that commit filled in. A passing build doesn't establish that the publisher's list is complete.

`check source init` is in the pre-release CLI 0.5.0-datasets.2 and not in 0.4.0. A Source made with that pre-release has no workflow, and Git ignores its four example files in `originals/EX-LANTERN/`. Add the workflow and commit those files with `git add -f`, or the check fails with `cannot_restore`. On `main`, and from the release after 0.5.0-datasets.2, `check source init` writes the workflow and lets Git keep those files.

From then on you don't fill in the commit yourself. A source-core release names the commit of the workflow for its core, and `check source init` writes the workflow at that commit. `check source update` moves `Source.lock` and an unchanged workflow to the new release in one step: both change or neither does. Only a `check` that is killed between the two files leaves them apart, and the next `check source update` says so and finishes. A workflow you changed stays as it is, and the update prints the commit to use. So does a workflow behind a `.github` or `.github/workflows` that is a link. A Source without the workflow gets none.

`check source init` and `check source update` take [source-core 0.20.0-article-span.2](https://github.com/checkablelaw/source-template/releases/tag/v0.20.0-article-span.2) unless you name another release. With 0.5.0-datasets.2, unpack that release and give its folder with `--from`. The Registry trial accepts workflow `bb88f96` with that core alone. A green check with another core doesn't count there. The public Registry doesn't take new Sources with a `datasets` folder yet.

If you keep a list of faulty legal references, use [`vlrs-check`](https://github.com/checkablelaw/actions/tree/main/vlrs-check). On every push it reads two things: `formalisation.json`, which describes your project, and your fault rows, a list with one possible fault per row. It tells you whether they still match the format that VLRS, the Verified Legal Reference Standard, shares with other projects. Both come from [a shared draft for projects on formal law](https://github.com/lexifina/awesome-formal-law/blob/main/STANDARDS.md), and [section 10 of VLRS](https://github.com/checkablelaw/vlrs/blob/main/core.md#10-the-extension-to-the-shared-files) adds fields to them. If your project doesn't have them yet, start with [your own fault file](#using-your-own-fault-file).

It looks for mistakes that slip in while a project grows: an id used twice, a date that doesn't exist, a row without a source, or a summary whose counts no longer equal the rows. It needs no token, and by default it opens no connection.

> [!NOTE]
> `vlrs-check` reads the format of your rows. To compare a citation with the publisher's file, use [`check law`](checking-a-citation.md).

The repository also has a folder `submit-finding`. That action is still being tested on made-up cases and has nowhere to send a report, so don't use it yet.

## Adding the workflow

To use the action, add this file to your repository as `.github/workflows/vlrs-check.yml`:

```yaml
name: VLRS check
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: checkablelaw/actions/vlrs-check@ff0201b07a16f1bb3b0e25542743f0c02a50581a
```

Both actions are pinned to a commit, so a later change to either one can't alter your build without your review. `vlrs-check` has no tagged release yet.

After the next push, open the run on GitHub. The job summary holds a table with each check, how many values it tested and how many issues it found.

## Failing the build

By default the action reports issues and lets the build pass, so you can add it to a project that still has some. Once your rows are clean, set `fail-on` to `issues` to keep them that way:

```yaml
      - uses: checkablelaw/actions/vlrs-check@ff0201b07a16f1bb3b0e25542743f0c02a50581a
        with:
          fail-on: issues
```

## Choosing the folder

The action looks in the root of your repository, in a folder named `vlrs` and one folder down from the root. If your files live somewhere else, name the folder with `path`:

```yaml
      - uses: checkablelaw/actions/vlrs-check@ff0201b07a16f1bb3b0e25542743f0c02a50581a
        with:
          path: research/results-2026
```

[The action's README](https://github.com/checkablelaw/actions/blob/main/vlrs-check/README.md#options) lists the other options and the limits on file size and number of rows.

## Running it locally

You can run the same check before you push. It's one Python file with no dependencies. Clone the action, and clone the VLRS repository for an example to check:

```sh
git clone --depth 1 https://github.com/checkablelaw/actions
git clone --depth 1 https://github.com/checkablelaw/vlrs
```

Then set `VC_PATH` to the folder you want to check:

```sh
VC_PATH=vlrs/runs/nl python3 -I -B actions/vlrs-check/vlrs_check.py
```

The report is the one you see on GitHub. It starts with the files it found and the first checks:

```text
## VLRS check: `nl`

- formalisation.json: jurisdiction 'NL', as_of '2026-12-09', as_known_on '2026-12-09'
- results/faults.csv: 933 rows, results/faults.jsonl: 933 rows; totals count results/faults.jsonl

| Check | Tested | Issues |
|---|---:|---:|
| formalisation.json parses | 1 | 0 |
| formalisation.json dates are real days | 4 | 0 |
| faults.csv and faults.jsonl hold the same ids | 1 | 0 |
```

To get exit code 1 when there are issues, as `fail-on` does on GitHub, set `VC_FAIL_ON=issues` as well.

## Using your own fault file

If your project already keeps its faults in a format of its own, you don't have to rewrite them. The action's repository includes `adapt.py`, which reads a CSV, JSON or Markdown file and writes the shared format, following a map that says which of your columns fills which field.

It comes with nine maps, made for existing projects, that you can copy from. [The README](https://github.com/checkablelaw/actions/blob/main/vlrs-check/README.md#adapt-your-own-fault-file) shows the command and explains how a map works.

## Next steps

To check the citations behind your rows, read [checking a citation](checking-a-citation.md).

---

Checked on 25 December 2026 with `checkablelaw/actions` at the pinned commit `ff0201b` and `checkablelaw/vlrs` at commit `d4e2dff`, run locally on Linux, x86_64.
