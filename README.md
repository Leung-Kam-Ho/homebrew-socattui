# homebrew-socattui

Homebrew tap for [SocatTUI](https://github.com/Leung-Kam-Ho/SocatTUI) - a TUI tool for configuring socat USB relay/bridging.

## Installation

You can install `socattui` via this tap using:

```bash
brew install leung-kam-ho/socattui/socattui
```

Alternatively, you can tap the repository first and then install:

```bash
brew tap leung-kam-ho/socattui
brew trust leung-kam-ho/socattui
brew install socattui
```

## Updates

To upgrade to the latest version of `socattui` once installed:

```bash
brew update
brew upgrade socattui
```

> `socat` and `python@3.12` are declared as formula dependencies and are installed automatically by Homebrew.

## Automated Releases (Maintainers)

Formula updates and bottle publishing are automated end-to-end from [`Leung-Kam-Ho/SocatTUI`](https://github.com/Leung-Kam-Ho/SocatTUI):

1. Push commits to `SocatTUI` using Conventional Commits (`fix:`, `feat:`).
2. Merge the auto-generated `release-please` PR (`chore(main): release X.Y.Z`) in `SocatTUI`.
3. `SocatTUI` automatically tags `vX.Y.Z`, creates the GitHub Release, and opens a bump PR here updating `url` and `sha256` in `Formula/socattui.rb`.
4. `.github/workflows/tests.yml` (`brew test-bot`) verifies tap syntax, tests the formula, and builds macOS and Linux bottles.
5. `.github/workflows/publish.yml` (`brew pr-pull`) triggers automatically once `brew test-bot` succeeds on an owner-authored PR with bottle artifacts, uploads the bottles to GitHub Releases, updates the `bottle do` block, and merges to `main`.

See [homebrew-release-guide.md](homebrew-release-guide.md) for architecture details and manual fallback steps.
