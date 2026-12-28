# VCRS for PHP

- [Introduction](#introduction)
- [Installation](#installation)
- [Checking a register](#checking-a-register)
    - [Exit codes](#exit-codes)
- [Checking from your own code](#checking-from-your-own-code)
    - [Handling an invalid export](#handling-an-invalid-export)
- [Next steps](#next-steps)

## Introduction

[VCRS for PHP](https://github.com/checkablelaw/vcrs-php) checks a claimant register against [VCRS](https://checkablelaw.org/standards/vcrs), the Verified Claimant Register Standard, in your own PHP application. You can grade the records, measure coverage and compute the snapshot root as part of your export, before anyone else sees it.

It was written apart from Checkable CLI, so the two can check each other. On the standard's example register, they print the same report.

## Installation

VCRS for PHP needs PHP 8.4 or later with the mbstring extension. Install it with Composer, together with the standard it checks against:

```sh
composer require checkablelaw/vcrs-php:dev-draft-0.2.0-beta.2 checkablelaw/vcrs:dev-draft-0.2.0-beta.2
```

> [!WARNING]
> Neither package has a tagged release under this name yet, so this installs both from their branch for the VCRS 0.2.0-beta.2 draft. The draft isn't released and can still change. The validator rejects an export that names the released version, 0.2.0-beta.1. Commit your `composer.lock`, so every install uses the same commit.

You name both packages because Composer installs a development version of a dependency only when you ask for it yourself. Use the same branch for both. Composer refuses a mix, and it refuses the draft of the standard beside a validator from `dev-main`.

## Checking a register

The package adds a `vcrs` command to `vendor/bin`. The standard comes with a fictional example register that you can use to try it:

```sh
vendor/bin/vcrs check vendor/checkablelaw/vcrs/templates/register.json --records=vendor/checkablelaw/vcrs/templates/records.csv
```

The report is the one `check register` prints, and [checking a register](checking-a-register.md#reading-the-result) explains how to read it. The `export`, `statement`, `manifest`, `proof` and `verify` commands work the same way. For JSON, add `--json`.

### Exit codes

`vcrs` gives each outcome a code of its own, where Checkable CLI uses three:

| Code | Meaning |
|---|---|
| 0 | The conditions of a level hold in the export |
| 1 | The conditions of no level hold |
| 2 | The command was used wrongly |
| 3 | The input isn't valid, or a file is missing |
| 4 | The export isn't consistent |
| 5 | The export doesn't verify: a fingerprint, the root or the manifest differs |
| 6 | The outcomes differ from the file you gave with `--expect` |
| 70 | The validator itself failed |

> [!WARNING]
> Code 0 covers only what a program can read from the export. An independent auditor and the representative's board establish whether the register meets a level.

## Checking from your own code

To use the result in your application, read the register and run the check yourself. Save this as `check.php` in the root of your project:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Steddle\Vcrs\Annex;
use Steddle\Vcrs\Check;
use Steddle\Vcrs\Register;

$templates = __DIR__.'/vendor/checkablelaw/vcrs/templates';

$register = Register::read("{$templates}/register.json", "{$templates}/records.csv");
$report = Check::run($register, Annex::load($register->data['annex']));

echo json_encode($report->counts())."\n";
echo $report->verified() ? "stated values match\n" : "stated values differ\n";

foreach ($report->findings as $finding) {
    echo "{$finding['pointer']}: {$finding['message']}\n";
}
```

Then run it:

```sh
php check.php
```

```text
{"A":1,"B":2,"C":2,"D":2,"inactive":1}
stated values match
```

The `counts` method gives the active records per grade, and the number that aren't active. Use these three methods to judge the export as a whole:

| Method | What it tells you |
|---|---|
| `verified()` | Whether the grades, fingerprints, root and manifest the export states are the ones its facts give |
| `consistent()` | Whether the export can be read in only one way, without a record id used twice, for example |
| `level()` | The highest level whose export conditions all hold, or `null` if there is none |

None of them shows that the register meets a level. That also takes an auditor's check. Every problem is in `findings`, with a pointer to the place in the export. The example has none.

### Handling an invalid export

If the export is missing a required field or holds a value the standard doesn't allow, `Register::read` throws an `InvalidRegister` exception. Its `errors` property lists every problem:

```php
use Steddle\Vcrs\InvalidRegister;

try {
    $register = Register::read($path);
} catch (InvalidRegister $invalid) {
    foreach ($invalid->errors as $error) {
        echo "{$error}\n";
    }
}
```

## Next steps

If you want a second opinion on the same export, [check it with Checkable CLI](checking-a-register.md). If the two disagree, one of them has a bug or the standard has a gap.

If a check passes where it should fail, [report it privately](https://github.com/checkablelaw/vcrs-php/security/advisories/new), as [the security policy](https://github.com/checkablelaw/.github/blob/main/SECURITY.md) asks. For any other difference, [open an issue](https://github.com/checkablelaw/vcrs-php/issues).

> [!WARNING]
> Never put a real export in a report or an issue. Reproduce the difference with the example register or with made-up records.

---

Checked on 22 December 2026 with `checkablelaw/vcrs-php` at commit `23cda15`, `checkablelaw/vcrs` at commit `369e9ad` and PHP 8.5.13, on macOS, Apple silicon. The installation from the draft branch and both checks ran again on 23 December 2026 at commits `6c818f1` and `74e22f4`, from local copies of the repositories, with PHP 8.4.29 on Debian 13, x86_64.
