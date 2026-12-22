# Installation

Install Checkable CLI to get `check`, the command that checks citations, registers and seals on your own machine. Download a binary, or build it from source with Rust.

## Download a binary

Release 0.1.0 has a binary for each of these platforms:

| Platform | File |
|---|---|
| macOS on Apple silicon | `check-0.1.0-aarch64-apple-darwin` |
| macOS on Intel | `check-0.1.0-x86_64-apple-darwin` |
| Linux on x86_64 | `check-0.1.0-x86_64-unknown-linux-musl` |
| Linux on arm64 | `check-0.1.0-aarch64-unknown-linux-musl` |

There's no Windows binary.

1. Download the binary and the release's list of fingerprints. Set `bin` to the file for your platform:

   ```sh
   bin=check-0.1.0-aarch64-apple-darwin
   release=https://github.com/checkablelaw/checkable-cli/releases/download/v0.1.0
   curl -fLO "$release/$bin" -fLO "$release/SHA256SUMS"
   ```

2. Compare the binary's fingerprint with the one the release lists. On Linux, use `sha256sum` in place of `shasum -a 256`:

   ```sh
   want=$(grep "  $bin\$" SHA256SUMS | cut -d' ' -f1)
   got="sha256:$(shasum -a 256 "$bin" | cut -d' ' -f1)"
   [ "$got" = "$want" ] && echo "fingerprint matches" || echo "fingerprint differs"
   ```

   Continue only when it prints `fingerprint matches`.

3. Put the binary on your path as `check`:

   ```sh
   mkdir -p ~/.local/bin
   install -m 755 "$bin" ~/.local/bin/check
   ```

   If your shell can't find `check` afterwards, add `export PATH="$HOME/.local/bin:$PATH"` to its profile and open a new terminal.

## Build from source

This needs stable Rust 1.88 or later and a C compiler:

```sh
cargo install --locked --git https://github.com/checkablelaw/checkable-cli --tag v0.1.0 checkable-cli
```

## Confirm it works

```sh
check --supports
```

It prints the version of each standard this release checks against:

```text
check 0.1.0
  seal      Seal 1.0 (fingerprint, canonical JSON, statement)
  law       VLRS 0.1.0-beta.1
  register  VCRS 0.2.0-beta.2
```

VLRS 0.1.0-beta.2 is a draft, and release 0.1.0 can't check a file that names it.

## Network use

`check` reads only the files you give it. It connects to a publisher only when you pass `--fetch`.

## Next

[Run your first check](first-check.md).

---

Checked on 22 December 2026 with Checkable CLI 0.1.0 on macOS, Apple silicon.
