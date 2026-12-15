# gethash/homebrew-tap

Homebrew formulae for [gethash](https://github.com/gethash) tools.

## Install the tap

```sh
brew tap gethash/tap
```

## Formulas

| Formula | Description | Source |
|---------|-------------|--------|
| [boozle](Formula/boozle.rb) | Fullscreen PDF presenter with auto-advance, spiritual successor to Impressive | [gethash/boozle](https://github.com/gethash/boozle) |
| [sulky](Formula/sulky.rb) | Cockpit for coding agents in git worktrees: daemon, CLI and TUI (macOS, Linux) | [gethash/sulky](https://github.com/gethash/sulky) |

## Casks

| Cask | Description | Source |
|------|-------------|--------|
| [sulky-app](Casks/sulky-app.rb) | sulky's macOS app, with the CLI inside (Apple silicon, updates itself) | [gethash/sulky](https://github.com/gethash/sulky) |

## Usage

```sh
brew install gethash/tap/<formula>
```

For example:

```sh
brew install gethash/tap/boozle
```

## Platform notes

- **macOS** — requires Xcode Command Line Tools (`xcode-select --install`); no additional dependencies needed.
- **Linux** — Mesa and X11 extension libraries are pulled in automatically by Homebrew.

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)
