# opencode-desktop-git

Arch Linux package for [OpenCode Desktop](https://github.com/anomalyco/opencode),
the Rune desktop client, built from `packages/desktop` on the upstream `dev` branch.

## Install

    paru -S opencode-desktop-git

Prebuilt binary (x86_64):

    paru -S opencode-desktop-git-bin

## Update

    paru -Syu --devel

## Notes

- This replaces the former `opencode-rune-git` packaging: the desktop client
  was imported into `packages/desktop` of anomalyco/opencode.
- Installs `/usr/bin/opencode-desktop` (plus an `opencode-rune` compatibility
  symlink); provides `opencode-desktop` and `opencode-rune`.
- Conflicts with the official `opencode-desktop` (Electron) package, with
  `opencode-desktop-git-bin`, and with `opencode-rune-git` / `opencode-rune-git-bin`.
- Requires the `opencode` CLI.
- The desktop entry starts the app with `OPENCODE_FLAGS=full_codemode`.
- Requires the `opencode` CLI. `!lto` is required; makepkg's LTO breaks the
  `ring` link.

AUR: https://aur.archlinux.org/packages/opencode-desktop-git
AUR bin: https://aur.archlinux.org/packages/opencode-desktop-git-bin

License: MIT

## CI

- autoupdate checks the latest desktop commit on upstream `dev`, updates
  pkgver, validates package metadata with namcap and makepkg --printsrcinfo,
  then pushes to AUR.
- build-test builds the package in a clean Arch container weekly, after each
  update (dispatched by autoupdate), and on demand.
- publish-bin publishes the built package as a GitHub release and pushes the
  `opencode-desktop-git-bin` AUR package.
