# homebrew-yasm (private)

Private Homebrew tap for yasm. Releases are published by `Apps/Tools/release-mac.sh` in the yasm repo.

```sh
export HOMEBREW_GITHUB_API_TOKEN=$(gh auth token)   # put in ~/.zshrc; needs access to this repo
brew tap rszabo50/yasm https://github.com/rszabo50/homebrew-yasm
brew install --cask rszabo50/yasm/yasm
```
