# vega-llc/homebrew-aiterm

Homebrew tap for [**AITerm**](https://ai-term.com/) — a native macOS terminal with AI built into the command loop (propose → approve → run, plus `/fix` and `/explain`).

## Install

Requires an Apple Silicon Mac running macOS Ventura 13 or later.

```sh
brew install --cask vega-llc/aiterm/ai-term
```

You can also add the tap first and then install the app.

```sh
brew tap vega-llc/aiterm
brew install --cask ai-term
```

## Updates

AITerm updates itself via its built-in Sparkle updater (EdDSA-signed appcast), so the cask is marked `auto_updates true` — `brew upgrade` won't fight the in-app updater. The cask version is kept in sync with the [appcast](https://ai-term.com/appcast.xml) via `brew livecheck`.

## Uninstall

```sh
brew uninstall --cask ai-term
```

Uninstalling leaves your app data and preferences in place. To remove them as well, use `brew uninstall --zap --cask ai-term` instead. Uninstalling does not cancel a Pro subscription. [Manage billing in Link](https://app.link.com/).
