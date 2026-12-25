# Installation

- [What you need](#what-you-need)
- [Downloading and verifying](#downloading-and-verifying)
    - [macOS on Apple silicon](#macos-on-apple-silicon)
    - [macOS on Intel](#macos-on-intel)
    - [Linux on Intel or AMD](#linux-on-intel-or-amd)
    - [Linux on Arm](#linux-on-arm)
- [Adding it to your path](#adding-it-to-your-path)
- [Building from source](#building-from-source)
- [Supported versions](#supported-versions)
- [Network use](#network-use)
- [Next steps](#next-steps)

Checkable CLI gives you one command, `check`, which checks citations, registers and seals on your own machine. Release 0.1.0 runs on macOS and Linux. It has no Windows binary.

## What you need

You need `curl` and your system's CA certificates to download the binary, and Git for the guides that use files from our repositories. [Your first check](first-check.md) doesn't need Git.

macOS comes with `curl` and the certificates. If `git --version` fails, install Git with Apple's command line tools:

```sh
xcode-select --install
```

A new Ubuntu or Debian system can lack all three. This installs them. In a container you're often root and have no `sudo`: leave `sudo` out there.

```sh
sudo apt-get update
sudo apt-get install -y curl ca-certificates git
```

## Downloading and verifying

Each platform has its own binary. To see which one you need, ask your system what it is:

```sh
uname -sm
```

| It prints | Go to |
|---|---|
| `Darwin arm64` | [macOS on Apple silicon](#macos-on-apple-silicon) |
| `Darwin x86_64` | [macOS on Intel](#macos-on-intel) |
| `Linux x86_64` | [Linux on Intel or AMD](#linux-on-intel-or-amd) |
| `Linux aarch64` | [Linux on Arm](#linux-on-arm) |

The commands for your platform download the binary with the fingerprints the release publishes, and compare the two. When they match, the last line is the file's name followed by `OK`.

> [!WARNING]
> If you see `FAILED` or no `OK`, don't run the binary. Delete it and download it again.

### macOS on Apple silicon

For a Mac with an M1 chip or later:

```sh
bin=check-0.1.0-aarch64-apple-darwin
release=https://github.com/checkablelaw/cli/releases/download/v0.1.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
grep "  $bin\$" SHA256SUMS | sed 's/^sha256://' | shasum -a 256 -c -
```

### macOS on Intel

For a Mac with an Intel processor:

```sh
bin=check-0.1.0-x86_64-apple-darwin
release=https://github.com/checkablelaw/cli/releases/download/v0.1.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
grep "  $bin\$" SHA256SUMS | sed 's/^sha256://' | shasum -a 256 -c -
```

### Linux on Intel or AMD

For a computer or server with a 64-bit Intel or AMD processor:

```sh
bin=check-0.1.0-x86_64-unknown-linux-musl
release=https://github.com/checkablelaw/cli/releases/download/v0.1.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
grep "  $bin\$" SHA256SUMS | sed 's/^sha256://' | sha256sum -c -
```

### Linux on Arm

For a computer or server with a 64-bit Arm processor:

```sh
bin=check-0.1.0-aarch64-unknown-linux-musl
release=https://github.com/checkablelaw/cli/releases/download/v0.1.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
grep "  $bin\$" SHA256SUMS | sed 's/^sha256://' | sha256sum -c -
```

## Adding it to your path

Once you see `OK`, install the binary as `check`. Run this in the same terminal, because it uses the `bin` you set there:

```sh
mkdir -p ~/.local/bin
install -m 755 "$bin" ~/.local/bin/check
export PATH="$HOME/.local/bin:$PATH"
check --version
```

```text
check 0.1.0
```

You can use `check` in this terminal right away. To have it in every new one, add the `export` line to `~/.zshrc` on macOS or `~/.bashrc` on Ubuntu and Debian.

## Building from source

If you already use Rust, Cargo can build and install the same release. You need stable Rust 1.88 or later and a C compiler:

```sh
cargo install --locked --git https://github.com/checkablelaw/cli --tag v0.1.0 checkable-cli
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

> [!WARNING]
> Release 0.1.0 checks law against the released version of VLRS, but registers against the draft of VCRS. It rejects a register export that names VCRS 0.2.0-beta.1, the released version. It also fails a file of law that names VLRS 0.1.0-beta.2, the draft.

## Network use

By default, `check` works offline and reads only the files you give it. When it needs a publisher's file you don't have, pass `--fetch` and it downloads the file. A file that is already in the cache isn't downloaded again.

> [!WARNING]
> The download address comes from the file you check. If someone else wrote that file, make sure its URLs lead to the publisher before you add `--fetch`.

## Next steps

With `check` installed, [run your first check](first-check.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 on macOS 27 on Apple silicon and Ubuntu 24.04 on x86_64. The macOS file for Intel ran under Rosetta, and the Linux file for Arm in an emulator.
