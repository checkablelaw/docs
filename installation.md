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

Use `check` to check citations, registers and seals on macOS or Linux. [CLI 0.4.0](https://github.com/checkablelaw/cli/releases/tag/v0.4.0) checks the [passage, displayed text and dates](checking-a-citation.md#integrity-fidelity-and-validity) separately. There's no Windows binary.

## What you need

To [build a Source with the locked core](building-a-source.md#building-with-a-locked-core), you also need Linux and [source-core 0.19.0](https://github.com/checkablelaw/source-template/releases/tag/v0.19.0). The CLI runs on both Intel and Apple silicon Macs, but this core release has no macOS binary or matching digest in `Source.lock`. On a Mac, [build the template with Cargo](building-a-source.md#starting-from-the-template).

CLI 0.4.0, the release this page installs, takes only the older route, as CLI 0.3.0 did: a Source without datasets, on source-core 0.19.0. A Source with datasets needs `check source init` and source-core 0.20.0, which CLI 0.4.0 doesn't have: read [starting a Source with datasets](building-a-source.md#starting-a-source-with-datasets) first.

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
bin=check-0.4.0-aarch64-apple-darwin
release=https://github.com/checkablelaw/cli/releases/download/v0.4.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
grep "  $bin\$" SHA256SUMS | sed 's/^sha256://' | shasum -a 256 -c -
```

### macOS on Intel

For a Mac with an Intel processor:

```sh
bin=check-0.4.0-x86_64-apple-darwin
release=https://github.com/checkablelaw/cli/releases/download/v0.4.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
grep "  $bin\$" SHA256SUMS | sed 's/^sha256://' | shasum -a 256 -c -
```

### Linux on Intel or AMD

For a computer or server with a 64-bit Intel or AMD processor:

```sh
bin=check-0.4.0-x86_64-unknown-linux-musl
release=https://github.com/checkablelaw/cli/releases/download/v0.4.0
curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
grep "  $bin\$" SHA256SUMS | sed 's/^sha256://' | sha256sum -c -
```

### Linux on Arm

For a computer or server with a 64-bit Arm processor:

```sh
bin=check-0.4.0-aarch64-unknown-linux-musl
release=https://github.com/checkablelaw/cli/releases/download/v0.4.0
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
check 0.4.0
```

You can use `check` in this terminal right away. To have it in every new one, add the `export` line to `~/.zshrc` on macOS or `~/.bashrc` on Ubuntu and Debian.

## Building from source

If you already use Rust, Cargo can build and install the same release. You need stable Rust 1.88 or later and a C compiler:

```sh
cargo install --locked --git https://github.com/checkablelaw/cli --tag v0.4.0 checkable-cli
```

## Supported versions

Each standard has its own version number, separate from Checkable CLI's. To see which versions your copy checks against, use the `--supports` option:

```sh
check --supports
```

```text
check 0.4.0
  seal      Seal 1.0 (fingerprint, canonical JSON, statement)
  law       VLRS 0.1.0-beta.1, released, and VLRS 0.1.0-beta.2, the current draft
  register  VCRS 0.2.0-beta.2
```

> [!WARNING]
> For registers the CLI checks only the VCRS 0.2.0-beta.2 draft. It rejects an export that names VCRS 0.2.0-beta.1.

## Network use

By default, `check` works offline. `check source` reads the repository you run it in. On `main`, and from the release after 0.5.0-datasets.2, `check source init`, `install` and `update` download source-core from its releases on GitHub unless you pass `--from`. When `check law` needs a publisher's file you don't have, pass `--fetch` to download it. It reuses files in the cache.

> [!WARNING]
> The download address comes from the file you check. If someone else wrote that file, make sure its URLs lead to the publisher before you add `--fetch`.

## Next steps

With `check` installed, [run your first check](first-check.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 on macOS 27 on Apple silicon and Ubuntu 24.04 on x86_64. The macOS file for Intel ran under Rosetta, and the Linux file for Arm in an emulator.

On 27 December 2026 we verified all four SHA-256 digests for CLI 0.3.0. On Debian 13, x86_64, we ran the same 14 examples with the published Linux binary and the build from the Git tag. We ran `check --supports` with the Linux Arm binary under QEMU. The [release jobs](https://github.com/checkablelaw/cli/actions/runs/52137394808) ran the Mac binaries.

On 28 December 2026 we verified all four SHA-256 digests for CLI 0.4.0, and ran `check --version` and `check --supports` with the published Linux binary for x86_64.
