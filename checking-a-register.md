# Checking a register

- [Introduction](#introduction)
- [Getting the example](#getting-the-example)
- [Checking an export](#checking-an-export)
    - [Reading the result](#reading-the-result)
    - [Changing a record](#changing-a-record)
- [Showing that a record is included](#showing-that-a-record-is-included)
- [Drafting a conformance statement](#drafting-a-conformance-statement)
- [Next steps](#next-steps)

## Introduction

A claimant register records the people who support or join a collective action. The `check register` command reads an export of that register and works out from the facts what [VCRS](https://checkablelaw.org/standards/vcrs), the Verified Claimant Register Standard, says about it: the grade of every record, the coverage of the class and the fingerprints that fix the register on a day.

The class is everyone the representative acts for, whether or not they signed up. Each record gets a grade from A to D, which says how well it is shown to be a real, distinct member of that class. A level, such as Verified, is what the representative claims for the register as a whole.

[The core of VCRS](https://checkablelaw.org/standards/vcrs/core) holds the rules that are the same in every country. Each annex covers one country. It keeps apart what the law requires, what VCRS asks beyond the law before you can claim a level, and what it only recommends. If you sit on the board of a representative organisation, [the self-assessment](https://github.com/checkablelaw/vcrs/blob/main/checklist/self-assessment.md) asks the same things as plain questions.

The check runs on your own machine and sends the export nowhere.

## Getting the example

The VCRS repository has a small example register for a fictional foundation, with eight records. Clone it to follow along:

```sh
git clone --depth 1 https://github.com/checkablelaw/vcrs
```

An export has two parts: `register.json` describes the action, the class and the sign-up flow, and `records.csv` holds one line per record. The records carry facts about each person, such as whether their contact channel was confirmed. They don't carry names.

## Checking an export

> [!WARNING]
> Checkable CLI 0.1.0 only accepts an export that names VCRS 0.2.0-beta.2, the current draft. It rejects one that names the released version, 0.2.0-beta.1, or an older one.

The example you cloned names the draft. For an export under the released version, the check stops with exit code 1:

```text
The input is not valid:
  /vcrs: this validator implements VCRS 0.2.0-beta.2, and the export names "0.2.0-beta.1".
```

This says nothing about the register itself. Don't change only the version in the file: the manifest covers it, so the check then reports `manifest_differs`.

Pass the register, and name the records with the `--records` option:

```sh
check register vcrs/templates/register.json --records=vcrs/templates/records.csv
```

```text
Stichting Voorbeeldclaim: Software that was sold and never delivered
VCRS 0.2.0-beta.2, Annex NL, reference date 2026-10-12

Denominator: 21 000 to 26 000 (RDW open data, registrations of the models concerned, times the take rate of package X in the defendant's annual report, 2026-09-01)

Represented claims: EUR 31 500 000 to 39 000 000 (The price of package X, €1 500 per car, times the denominator)

  Grade             Records   Coverage
  A or better             1   0.0038% to 0.0048%
  B or better             3   0.0115% to 0.0143%
  C or better             5   0.0192% to 0.0238%
  D, active               2
  D, not active           1

Why records hold their grade:
  B  identity_not_verified    2
  B  not_checked              1
  C  declared_only            2
  D  duplicate                1
  D  not_active               1
  D  not_distinct             1

Snapshot root: sha256:5d1da910ba01ac0d5325373a4dc0cec0f44c3fbcc885858966e988a411c337b9
Manifest: sha256:936bdba09f5bbd38436b7a521fd55dd05c6c124517d1206fdb4ac50fe8b550a3

Export conditions met for: Verified
The auditor's check, regeneration before each hearing and the representative's control are for the statement to attest.
```

If your system writes the register and its records as one JSON file, pass that file alone. The repository has the same example in that form, as `vcrs/templates/export.json`.

### Reading the result

The denominator is the size of the class, given as a range with its source. Coverage is the share of that class the register holds, so five records at grade C or better are 0.0192% to 0.0238% of 21 000 to 26 000 people.

The next table says why records hold their grade. Two records are at C because the person only declared that they belong to the class. If they sent an invoice, those records could move to B. [Section 11.5 of VCRS](https://github.com/checkablelaw/vcrs/blob/main/core.md#115-reasons) explains every reason.

> [!WARNING]
> "Export conditions met for: Verified" covers only what a program can read from the export. It doesn't mean that the register meets that level. An independent auditor checks the facts against the source records, and the representative's board answers for the claim.

### Changing a record

The snapshot root and the manifest are fingerprints of the register on its reference date. If a record changes afterwards, checking it against the original fingerprints shows the change. The example states those fingerprints, so change the day one person joined:

```sh
sed 's/r-0004,natural,active,,2026-09-03/r-0004,natural,active,,2026-09-04/' vcrs/templates/records.csv > changed.csv
check register vcrs/templates/register.json --records=changed.csv
```

The report now ends with the record that differs and the two fingerprints that no longer match, and the exit code is 1:

```text
The export does not verify, so it meets no level.
The auditor's check, regeneration before each hearing and the representative's control are for the statement to attest.

  ✗ fingerprint_differs at /records/3/fingerprint: Record r-0004 states fingerprint sha256:d2f28fc7d32ec1778f899cb1ed260883c385e28fdab66a8a14380a7093f79349; its canonical form gives sha256:d6ce82bae4da977652af1ed1d2b85739808f1efd376ea89290e13f248c0e90f2.
  ✗ root_differs at /anchor/root: The anchored root sha256:5d1da910ba01ac0d5325373a4dc0cec0f44c3fbcc885858966e988a411c337b9 is not the root of these records, sha256:0fdef818cf5b23791d60924fc14f5584cb231827042b16f907b321a749b6ac42.
  ✗ manifest_differs at /anchor/manifest: The anchored manifest sha256:936bdba09f5bbd38436b7a521fd55dd05c6c124517d1206fdb4ac50fe8b550a3 is not the manifest of this export, sha256:b1f709d5eac2d75aa45e52976fff91ca67230926a973521cc4ce5e606958a814.
```

## Showing that a record is included

If a person asks whether their record was in the register, you can show it without revealing anyone else's. Give them an inclusion proof for their record:

```sh
check register proof vcrs/templates/register.json --records=vcrs/templates/records.csv --record=r-0001 > proof.json
```

They also need the manifest, which commits to the whole register without listing its records. Use `--json` here, because `verify` reads the JSON form:

```sh
check register manifest vcrs/templates/register.json --records=vcrs/templates/records.csv --json > manifest.json
```

With those two files, anyone can check the proof:

```sh
check register verify proof.json --manifest=manifest.json
```

```text
✓ 'r-0001 sha256:7455813e083dfc3809f963b2b1d9945b15cf62ec5984d14f20904e1450097f7e' is in the snapshot under sha256:5d1da910ba01ac0d5325373a4dc0cec0f44c3fbcc885858966e988a411c337b9.
  The manifest sha256:936bdba09f5bbd38436b7a521fd55dd05c6c124517d1206fdb4ac50fe8b550a3 commits to that root: check its anchor's timestamp against this fingerprint.
```

The proof ties this record's id and fingerprint to the snapshot root in the manifest you passed. It doesn't show when that manifest existed. For that, check its timestamp, which is kept outside the manifest, against the manifest's fingerprint. The timestamp can be later than the reference date.

A proof doesn't show that the record counts towards the coverage. Records at grade D have a proof too.

## Drafting a conformance statement

When you claim a level, VCRS asks you to publish a conformance statement. The `statement` command drafts one from the export, for the level you name:

```sh
check register statement vcrs/templates/register.json --records=vcrs/templates/records.csv --level=verified > statement.json
```

The result is marked `"draft": true` until you add the auditor's details. Once the auditor has reported, run the command again with these options:

| Option | What it takes |
|---|---|
| `--auditor-firm` | The name of the firm |
| `--auditor-standard` | The standard the auditor worked to, such as ISRS 4400 |
| `--auditor-engagement` | `agreed_upon_procedures` or `assurance` |
| `--auditor-date` | The date of the report, such as 2026-12-01 |

If the export doesn't verify, the command drafts nothing and stops with exit code 1.

## Next steps

To use these results in a script, read about [output and exit codes](output.md). If your application runs on PHP, [VCRS for PHP](vcrs-php.md) does the same check in your own code.

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 and `checkablelaw/vcrs` at commit `369e9ad`, on macOS, Apple silicon. The commands also ran on 23 December 2026 at commit `3e2fc4d`, with exports that name both versions, on Debian 13, x86_64.
