# SEAL for PHP

- [Introduction](#introduction)
- [Installation](#installation)
- [Taking a fingerprint](#taking-a-fingerprint)
- [Fingerprinting data](#fingerprinting-data)
- [Writing a statement](#writing-a-statement)
- [Checking a file against a statement](#checking-a-file-against-a-statement)
- [Handling a refusal](#handling-a-refusal)
- [Next steps](#next-steps)

## Introduction

[SEAL for PHP](https://github.com/steddle/seal) takes fingerprints, and writes and reads statements under [SEAL](https://checkablelaw.org/standards/seal), the Standard for Evidence Anchoring and Linking, in your own PHP application. Steddle maintains it, as the Composer package `steddle/seal`.

The library doesn't make or check the proof that ties a statement to a time. [Checking a seal](checking-a-seal.md#checking-when-it-was-sealed) explains that step.

## Installation

SEAL for PHP needs PHP 8.3 or later with the mbstring extension. Install it with Composer:

```sh
composer require steddle/seal
```

This installs release 0.1.1, which is under the MIT licence.

## Taking a fingerprint

Create a file to work with:

```sh
printf 'The agreement, as both parties read it.\n' > agreement.txt
```

Save this as `fingerprint.php` in the root of your project:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Steddle\Seal\Fingerprint;

echo Fingerprint::of(file_get_contents(__DIR__.'/agreement.txt'))."\n";
```

Then run it:

```sh
php fingerprint.php
```

```text
sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341
```

[Section 1 of SEAL](https://github.com/checkablelaw/seal/blob/main/SPEC.md#1-fingerprint) sets out how a fingerprint is written. To compare two, read the one you were given with `Fingerprint::read` and call `equals`.

## Fingerprinting data

Two systems can store the same data with different spacing or in a different order. Turn it into its canonical form first, the one way SEAL writes that data, so both get the same fingerprint. Save this as `data.php`:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Steddle\Seal\Canonical;
use Steddle\Seal\Fingerprint;
use Steddle\Seal\Json;

$canonical = Canonical::json(Json::decode('{ "b": [1.0, 1e0], "a": null }'));

echo $canonical."\n";
echo Fingerprint::of($canonical)."\n";
```

```sh
php data.php
```

```text
{"a":null,"b":[1,1]}
sha256:7773f1869ee39f5725056bc017c029212c493fc74f94efce3058c544c753bb05
```

[Section 2 of SEAL](https://github.com/checkablelaw/seal/blob/main/SPEC.md#2-canonical-json) has the rules for this form.

## Writing a statement

A statement points at files by their fingerprints. Save this as `statement.php`:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Steddle\Seal\Fingerprint;
use Steddle\Seal\Reference;
use Steddle\Seal\Statement;

$file = Fingerprint::of(file_get_contents(__DIR__.'/agreement.txt'));

$statement = Statement::of([
    'form' => 'example.agreement/1',
    'file' => Reference::to($file, 'bytes')->toArray(),
    'stated_at' => '2026-12-22T09:00:00Z',
]);

file_put_contents(__DIR__.'/agreement.json', $statement->bytes());

echo $statement->fingerprint()."\n";
```

```sh
php statement.php
```

```text
sha256:c487ffa839a18957b91b8cecc2f523b84979fcc36395815a8184b3fc3a8a2432
```

Replace `example.agreement/1` with a name for your own layout. [Section 3 of SEAL](https://github.com/checkablelaw/seal/blob/main/SPEC.md#3-statement) has the rules for a statement.

## Checking a file against a statement

`Statement::read` refuses a statement that breaks the rules. `references` then lists what the statement points at. Save this as `check.php`:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Steddle\Seal\Fingerprint;
use Steddle\Seal\Statement;

$statement = Statement::read(file_get_contents(__DIR__.'/agreement.json'));
$reference = $statement->references()['/file'];
$file = Fingerprint::of(file_get_contents(__DIR__.'/agreement.txt'));

echo $reference->fingerprint->equals($file) ? "same file\n" : "another file\n";
```

```sh
php check.php
```

```text
same file
```

> [!WARNING]
> A match shows that you hold the file the statement names. It doesn't show when the statement existed or who made it. `stated_at` is the issuer's own clock.

## Handling a refusal

When the library can't accept a value, it throws a `Refused` exception. Its `why` property holds a fixed code, so your code doesn't depend on the message. Save this as `refused.php`:

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Steddle\Seal\Json;
use Steddle\Seal\Refused;

try {
    Json::decode('{"id": 1, "id": 2}');
} catch (Refused $refused) {
    echo "{$refused->why} at {$refused->pointer}\n";
}
```

```sh
php refused.php
```

```text
duplicate_name at /id
```

`pointer` is `null` when the refusal isn't about one member.

## Next steps

To check the same statement with a tool written apart from this library, pass it to [`check seal`](checking-a-seal.md#checking-the-files-it-names). If the two disagree, [open an issue](https://github.com/steddle/seal/issues).

---

Checked on 23 December 2026 with `steddle/seal` 0.1.1 and PHP 8.4.29, on Debian 13, x86_64.
