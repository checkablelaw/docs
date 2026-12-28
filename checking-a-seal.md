# Checking a seal

- [Introduction](#introduction)
- [Writing a statement](#writing-a-statement)
- [Checking the statement](#checking-the-statement)
    - [Checking the files it names](#checking-the-files-it-names)
    - [Catching a changed file](#catching-a-changed-file)
- [Checking when it was sealed](#checking-when-it-was-sealed)
- [Next steps](#next-steps)

## Introduction

A seal shows that a file is identical to one that existed no later than a certain time. It has two parts: a statement, which names files by their fingerprints, and a proof, which ties that statement to a block in the Bitcoin blockchain. The `check seal` command checks the statement and the files. You check the proof with other tools, as [described below](#checking-when-it-was-sealed).

The rules are in [SEAL](https://checkablelaw.org/standards/seal), the Standard for Evidence Anchoring and Linking, which is short enough to read in one sitting.

## Writing a statement

If someone gave you a sealed file, you already have a statement and can skip to [checking it](#checking-the-statement). To try the command without one, create a file and take its [fingerprint](fingerprints.md):

```sh
printf 'The agreement, as both parties read it.\n' > agreement.txt
check seal fingerprint agreement.txt
```

```text
sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341
```

A statement is a JSON object that points at that file. Its `form` names the layout and who issues it, and `over` says that the fingerprint was taken over the file's bytes:

```sh
cat > agreement.json <<'JSON'
{
  "form": "example.agreement/1",
  "file": {
    "fingerprint": "sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341",
    "over": "bytes"
  },
  "stated_at": "2026-12-22T09:00:00Z"
}
JSON
```

## Checking the statement

Pass the statement to `check seal`:

```sh
check seal agreement.json
```

```text
checking a Seal statement
ok   agreement.json keeps the statement rules (Seal 1.0, section 3)
form example.agreement/1, fingerprint sha256:c487ffa839a18957b91b8cecc2f523b84979fcc36395815a8184b3fc3a8a2432
not checked /file over bytes, sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341: no file given that it is taken over
the proof (OpenTimestamps) is not checked by this tool
```

The statement follows the rules, and you see its own fingerprint. The file it names is `not checked`, because you haven't given it yet.

> [!WARNING]
> A line that says `not checked` doesn't change the exit code, so this command still exits with 0. In a script, pass every file the statement names, then look for `not checked` in the output. With `--json`, those lines have the status `note`, and `not_checkable` stays 0.

### Checking the files it names

Add the files after the statement:

```sh
check seal agreement.json agreement.txt
```

```text
checking a Seal statement
ok   agreement.json keeps the statement rules (Seal 1.0, section 3)
form example.agreement/1, fingerprint sha256:c487ffa839a18957b91b8cecc2f523b84979fcc36395815a8184b3fc3a8a2432
ok   /file over bytes, sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341: agreement.txt
the proof (OpenTimestamps) is not checked by this tool
```

### Catching a changed file

Now suppose that someone sends you another version of the agreement and says that it's the sealed one:

```sh
printf 'The agreement, as one party read it.\n' > changed.txt
check seal agreement.json changed.txt
```

The statement holds no fingerprint for that file, so the check fails with exit code 1:

```text
checking a Seal statement
ok   agreement.json keeps the statement rules (Seal 1.0, section 3)
form example.agreement/1, fingerprint sha256:c487ffa839a18957b91b8cecc2f523b84979fcc36395815a8184b3fc3a8a2432
not checked /file over bytes, sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341: no file given that it is taken over
FAIL changed.txt is pointed at by the statement
    no reference holds sha256:c328e42e065befe8d8b825a0b4a06577ec0400e225bbb2f5fd4b7fc34075cf2b
the proof (OpenTimestamps) is not checked by this tool
```

## Checking when it was sealed

The `stated_at` field in a statement is the issuer's own clock, so it proves nothing by itself. The time comes from the proof, a separate file that OpenTimestamps makes. It leads from the statement's fingerprint to a Bitcoin block. The statement existed no later than the time of that block, which is accurate to a few hours.

Checkable CLI doesn't check that proof. [Section 5 of the SEAL specification](https://github.com/checkablelaw/seal/blob/main/SPEC.md#5-checking-a-seal) shows how to do it with the OpenTimestamps client and a block explorer.

> [!NOTE]
> A seal says nothing about who made or sent a file. It isn't an electronic signature, an electronic seal or a qualified time stamp under the EU eIDAS Regulation.

## Next steps

To act on the result in a script, read about [output and exit codes](output.md). To write or read statements in your own PHP code, use [SEAL for PHP](seal-php.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 on macOS, Apple silicon.
