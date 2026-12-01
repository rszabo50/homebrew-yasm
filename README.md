# homebrew-yasm

> [!CAUTION]
> **yasm is pre-alpha software. Do not rely on it.**
> It is an early, unfinished experiment. It may lose, corrupt or fail to sync your data; its file formats and
> sync may change in ways that require starting over; and it has had no independent security review.
> There is no support and no warranty of any kind. **Do not make yasm the only place you keep a password.**

Homebrew tap for **yasm**, a zero-knowledge password manager for macOS (with iPhone/iPad builds to follow).

## Install

```sh
brew install --cask rszabo50/yasm/yasm
```

Update with `brew update && brew upgrade --cask yasm`. Builds are signed with Developer ID and notarized by Apple.

Requires macOS 14 (Sonoma) or later.

## Uninstall

```sh
brew uninstall --cask yasm
```

Your vault is **not** removed; it stays in `~/Library/Containers/dev.yasm.app`. Delete that folder yourself
if you want it gone (after exporting anything you need).
