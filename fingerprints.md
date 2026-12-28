# Fingerprints

- [Introduction](#introduction)
- [Taking a fingerprint](#taking-a-fingerprint)
- [Changing one letter](#changing-one-letter)
- [Fingerprinting JSON](#fingerprinting-json)
- [What a fingerprint shows](#what-a-fingerprint-shows)
- [Next steps](#next-steps)

## Introduction

A fingerprint is a short value computed from the bytes of a file. The same bytes always give the same fingerprint, on any machine and with any tool. If two people compute the same one, they hold the same file, and neither has to send it to the other to find out.

The Verified Legal Reference Standard (VLRS) and the Verified Claimant Register Standard (VCRS) use the fingerprint that [SEAL](https://github.com/checkablelaw/seal/blob/main/SPEC.md#1-fingerprint), the Standard for Evidence Anchoring and Linking, defines: the SHA-256 of the bytes, written as `sha256:` and 64 lowercase hexadecimal characters.

## Taking a fingerprint

Create a small file to try this with:

```sh
printf 'The agreement, as both parties read it.\n' > agreement.txt
```

Then pass it to `check seal fingerprint`:

```sh
check seal fingerprint agreement.txt
```

```text
sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341
```

You don't need Checkable CLI for this. Your system's own SHA-256 command gives the same 64 characters, without the `sha256:` in front. On Linux, use `sha256sum` in place of `shasum -a 256`:

```sh
shasum -a 256 agreement.txt
```

```text
a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341  agreement.txt
```

## Changing one letter

A fingerprint covers every byte, including spaces and line endings. To see what a small edit does, write the same sentence with a capital B:

```sh
printf 'The agreement, as Both parties read it.\n' > edited.txt
check seal fingerprint edited.txt
```

```text
sha256:90fcc0195f9e7e7bfcfac3fe390b03c98a08886d1d24f3df6d210a9351875c10
```

One letter changed, and the two fingerprints look unrelated. They tell you that the files differ. To find out where, compare the files themselves.

> [!NOTE]
> Take the fingerprint of the file exactly as the publisher served it. If your editor changes a line ending or your parser rewrites the XML, you get another fingerprint for the same words.

## Fingerprinting JSON

Two JSON files can hold the same data with their fields in another order or with other spacing. As files, they have different fingerprints:

```sh
echo '{"b":2,"a":1}' > one.json
printf '{\n  "a": 1,\n  "b": 2\n}\n' > two.json
check seal fingerprint one.json
check seal fingerprint two.json
```

```text
sha256:21e15bd7f77a30fef3f21276e3d98cb363575f826663a994911cb1bc95674f01
sha256:080d51f49b27c73d17f51f3b808515a425d16218aa40021eed2ca1d204e59224
```

When the data matters and the layout doesn't, SEAL takes the fingerprint over the canonical form of the JSON. That form sorts the fields and drops the spacing, so both files become the same bytes. The `canonical` command prints it:

```sh
check seal canonical two.json
```

```text
{"a":1,"b":2}
```

## What a fingerprint shows

A matching fingerprint shows that two files are the same, byte for byte. It doesn't show who made the file, when it was made or whether its contents are true.

VLRS, VCRS and SEAL each add something to it:

- A VLRS citation says which law and which passage you mean, so a reader can get the publisher's file and compare.
- A VCRS manifest has one fingerprint for a whole register, so a later change to any record shows.
- A SEAL statement can be stamped in time, which shows that the file existed no later than that moment.

## Next steps

See [what a check proves](what-a-check-proves.md) for the limits of each check, or [check a seal](checking-a-seal.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 on macOS, Apple silicon.
