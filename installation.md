# Installation

- [Installing Checkable CLI](#installing-checkable-cli)
    - [Downloading a binary](#downloading-a-binary)
    - [Verifying the download](#verifying-the-download)
    - [Adding it to your path](#adding-it-to-your-path)
- [Building from source](#building-from-source)
- [Supported versions](#supported-versions)
- [Network use](#network-use)
- [Next steps](#next-steps)

## Installing Checkable CLI

Checkable CLI gives you one command, `check`, which checks citations, registers and seals on your own machine. Release 0.1.0 runs on macOS and Linux. It has no Windows binary.

### Downloading a binary

First, find the file for your platform:

| Platform | File |
|---|---|
| macOS on Apple silicon | `check-0.1.0-aarch64-apple-darwin` |
| macOS on Intel | `check-0.1.0-x86_64-apple-darwin` |
| Linux on x86_64 | `check-0.1.0-x86_64-unknown-linux-musl` |
| Linux on arm64 | `check-0.1.0-aarch64-unknown-linux-musl` |

Then set `bin` to that file and download it, together with the fingerprints the release publishes:

```sh
bin=check-0.1.0-aarch64-apple-darwin
release=https://github.com/checkablelaw/checkable-cli/releases/download/v0.1.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
```

### Verifying the download

Before you run the binary, compare its fingerprint with the one the release lists:

```sh
want=$(grep "  $bin\$" SHA256SUMS | cut -d' ' -f1)
got="sha256:$(shasum -a 256 "$bin" | cut -d' ' -f1)"
[ "$got" = "$want" ] && echo "fingerprint matches" || echo "fingerprint differs"
```

On Linux, use `sha256sum` in place of `shasum -a 256`.

> [!WARNING]
> If this prints `fingerprint differs`, don't run the binary. Delete it and download it again.

### Adding it to your path

Once the fingerprint matches, install the binary as `check` in a folder on your path:

```sh
mkdir -p ~/.local/bin
install -m 755 "$bin" ~/.local/bin/check
```

If your shell can't find `check` afterwards, add `export PATH="$HOME/.local/bin:$PATH"` to its profile and open a new terminal.

## Building from source

If you already use Rust, Cargo can build and install the same release. You need stable Rust 1.88 or later and a C compiler:

```sh
cargo install --locked --git https://github.com/checkablelaw/checkable-cli --tag v0.1.0 checkable-cli
```

## Supported versions

Each standard has its own version number, separate from Checkable CLI's. To see which versions your copy checks against, use the `--supports` option:

```sh
check --supports
```

```text
check 0.1.0
  seal      Seal 1.0 (fingerprint, canonical JSON, statement)
  law       VLRS 0.1.0-beta.1
  register  VCRS 0.2.0-beta.2
```

> [!NOTE]
> The current draft of VLRS is 0.1.0-beta.2. Release 0.1.0 fails a file that names that version.

## Network use

By default, `check` works offline and reads only the files you give it. When it needs a publisher's file you don't have, pass `--fetch` and it downloads the file. It only fills gaps: a file that is already in the cache isn't downloaded again.

> [!WARNING]
> The download address comes from the file you check. If someone else wrote that file, make sure its URLs lead to the publisher before you add `--fetch`.

## Next steps

With `check` installed, [run your first check](first-check.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 on macOS, Apple silicon.
