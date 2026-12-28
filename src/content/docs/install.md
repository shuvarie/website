---
title: Install
description: "The one-line installer, AUR, Nix or Cargo, then survive the first run."
group: Getting started
order: 1
---

<script>
	import Aside from '#lib/components/Aside.svelte';
</script>

Shuvarie ships as a single binary, `shuvarie`. The installer script unpacks the
prebuilt release for your platform; AUR, Nix and Cargo give you the same program
from a package manager or a build.

<Aside kind="tip" title="this page is MDX">
	This callout is a Svelte component imported straight into the markdown. Docs
	are compiled by [mdsvex](https://mdsvex.pngwn.io), so any `.md` file under
	`src/content/docs` can import components, use live Svelte expressions, and
	still highlight code blocks with Shiki at build time.
</Aside>

## Requirements

- A terminal. Shuvarie is a TUI — it runs entirely inside your terminal.
- A supported platform: Linux (`x86_64`, `aarch64`) or macOS (`x86_64`,
  `arm64`). Windows builds are published as a `.zip` and an NSIS installer.
- One LLM provider to talk to: a local [Ollama](https://ollama.com), or an
  API key for OpenAI, Anthropic, Google, OpenRouter, Azure, AWS Bedrock,
  Vercel and more. You pick the provider on first launch.

## Installer script

The shortest path. It resolves the latest release, downloads the tarball for
your platform, verifies it against the release's `SHA256SUMS`, and drops the
binary on your `PATH`:

```sh
curl -fsSL https://shuvarie.org/install.sh | sh
```

- Linux: `x86_64` and `aarch64`, glibc by default — the build targets glibc
  2.17, so it runs from RHEL 7 onwards — or `--libc musl` for a fully static
  binary.
- macOS: `x86_64` and Apple Silicon.
- Windows: use the `.zip` or the `-setup-…exe` installer from the
  [releases page](https://github.com/shuvarie/shuvarie/releases).

<Aside kind="note" title="the Windows installer">
	The `-setup-…exe` NSIS installer offers four tasks, all ticked by default:
	add the install folder to `PATH`, create desktop and Start Menu shortcuts,
	and add **Open shuvarie here** to the folder right-click menu (which opens
	the agent in that folder through Windows Terminal, falling back to a plain
	console). A silent install has no task page, so the desktop shortcut is left
	off there: `shuvarie-setup.exe /S [/AllUsers | /CurrentUser]`.
</Aside>

It installs to `/usr/local/bin` when run as root and to `$HOME/.local/bin`
otherwise. When that directory is not already on your `PATH` the script says so
and prints the `export PATH=…` line for your shell profile.

The same script is in the repository as `scripts/install.sh`, so a checkout can
run it with options:

```sh
./scripts/install.sh --help
```

| Option | Meaning |
| ---------- | --------- |
| `-v`, `--version VER` | Install a specific version instead of the latest (`0.7.0` or `v0.7.0`) |
| `-d`, `--dir DIR` | Install the binary into `DIR` |
| `--libc LIBC` | Linux only: `gnu` (default) or `musl` (fully static) |
| `--no-verify` | Skip SHA-256 checksum verification |
| `-h`, `--help` | Show usage and exit |

Every flag has an environment twin — `SHUVARIE_VERSION`,
`SHUVARIE_INSTALL_DIR`, `SHUVARIE_LIBC` — and `GITHUB_TOKEN` is honoured when
resolving the latest release, which lifts the GitHub API rate limit. `curl` or
`wget` is required; `sha256sum`, `shasum` or `openssl` for the checksum.

<Aside kind="note" title="updates">
	Once installed, `shuvarie update` re-runs the same download, checksum check
	and in-place swap from inside the binary — no script to keep around. See
	[Usage → the command line](/docs/usage/cli#updating).
</Aside>

## Arch Linux (AUR)

The prebuilt binary, or the source build:

```sh
yay -S shuvarie-bin   # prebuilt binary
yay -S shuvarie       # built from source
```

`paru` and the rest of the AUR helpers work the same way.

## Install with Nix

With [Nix](https://nixos.org) (flakes enabled), straight from GitHub:

```sh
nix run github:shuvarie/shuvarie              # try it
nix profile install github:shuvarie/shuvarie  # keep it
```

Or from a checkout of the repository:

```sh
nix run .              # try it
nix profile install .  # keep it
nix develop            # toolchain shell (rustc, cargo, clippy, rustfmt, rust-analyzer)
```

The flake builds for `x86_64-linux`, `aarch64-linux`, `x86_64-darwin` and
`aarch64-darwin`. The first invocation builds the crate locally, which takes
a few minutes; later runs are instant.

<Aside kind="warn" title="first build is slow">
	Nix builds from source on the first run. If you would rather wait once, run
	`nix profile install` instead of `nix run` and keep the binary on your PATH.
</Aside>

## Build with Cargo

From a checkout of the repository, with a Rust toolchain
([rustup](https://rustup.rs) provides one):

```sh
cargo install --path .
```

## First run

`cd` into a project directory and run `shuvarie`. Two things happen the
first time:

1. **Provider setup.** With no LLM provider configured, Shuvarie takes over
   the screen with the welcome flow: an animated title page, the
   add-provider form, a model picker for the provider you just added, and a
   closing *all set* page. On the title page any key moves on (so
   <kbd>Enter</kbd> opens the form); on the closing page any key hands the
   terminal to the session. Pick a provider kind, give it a name, and paste
   an API key (local Ollama needs none) — until a provider is configured
   there is no way into a session. If your keys are already exported in the
   environment, the provider dialog's **Scan environment for keys…** row
   finds them in one step (the same scan [`/scan-providers`](/docs/usage/commands)
   and `shuvarie provider scan` run). The result is written to
   `~/.config/shuvarie/connections.kdl`. <kbd>Ctrl+C</kbd> asks to quit from
   every page.
2. **Workspace trust.** Shuvarie scans the project for agent instructions
   (`AGENTS.md`, `CLAUDE.md`), skills and config files, and asks what it may
   load. Confirm with <kbd>Enter</kbd>, or trim the checkboxes with
   <kbd>Space</kbd> first. See
   [Usage → Workspace trust](/docs/usage/trust).

That's it — type a prompt and start working. See
[Usage](/docs/usage) for the day-to-day flow and
[Configuration](/docs/configuration) for every setting.
