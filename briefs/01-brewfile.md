# Brief 01 — Brewfile

**Goal**: install every Homebrew-covered tool in one shot via `brew bundle`.

## Brewfile contents

Save this as `~/dotfiles-mac/Brewfile` (or wherever the user clones this repo) and run `brew bundle --file=…`.

```ruby
# Terminal emulator + multiplexer
cask "ghostty"
brew "zellij"

# Shell + prompt
# (system zsh 5.9 is fine; brew "zsh" only if you want fresher versions)
brew "starship"

# Runtime managers (elan installed separately in brief 03)
brew "mise"

# Editor
brew "neovim"

# CLI utilities — view / search / navigate
brew "bat"
brew "eza"
brew "fd"                  # note: formula name is "fd", NOT "fd-find" — different from Fedora
brew "ripgrep"
brew "fzf"
brew "zoxide"
brew "tealdeer"
brew "jq"
brew "btop"

# Git tooling
brew "git"                 # newer than the Xcode CLT stub git
brew "gh"
brew "lazygit"

# Secrets
brew "pass"
brew "gnupg"
brew "pinentry-mac"        # native macOS GPG password dialog

# Update / dotfile management
brew "topgrade"
brew "stow"

# GNU userland — makes portable bash scripts work without BSD-vs-GNU surprises
# (see MAPPING.md "Custom-script GNU-vs-BSD audit" for the full table)
brew "coreutils"           # ships greadlink / gdate / gsha256sum etc.
brew "findutils"           # ships gfind
brew "gnu-sed"             # ships gsed
brew "grep"                # ships ggrep (with -P/PCRE)
brew "gawk"                # ships gawk

# Font — cask lives in the default homebrew/cask tap since Homebrew 4.3.0
# (the old homebrew/cask-fonts tap was deprecated May 2024; no `brew tap` needed)
cask "font-jetbrains-mono-nerd-font"
```

## Steps

```bash
cd ~/dotfiles-mac      # or wherever you cloned this repo
brew bundle            # reads ./Brewfile by default
```

## Gotchas

- Formula name is **`fd`**, not `fd-find`. On Fedora, `fd-find` renames the
  binary to `fd`; on Homebrew, the formula is just `fd`. Don't paste
  `brew install fd-find` — it fails.
- `pinentry-mac` is macOS-only; installing it on Linux would fail. Not a
  problem here since we're on Mac, but it means the Brewfile isn't
  cross-platform.
- The GNU userland casks install `g`-prefixed variants (`gsed`, `ggrep`,
  `gsha256sum`, etc.) — the BSD versions remain the default. If any of
  Daniel's scripts break on Mac, either fix the script or symlink the `g`
  variant. Do NOT prepend `coreutils/libexec/gnubin` to PATH globally — it
  breaks other scripts that depend on BSD behavior.

## Verify

```bash
for t in ghostty zellij starship mise nvim bat eza fd rg fzf zoxide tldr jq btop \
         git gh lazygit pass gpg pinentry-mac topgrade stow greadlink gsed ggrep; do
  command -v "$t" >/dev/null 2>&1 && printf "OK  %s\n" "$t" || printf "MISS %s\n" "$t"
done
brew list --cask | grep -q ghostty && echo "OK  ghostty cask"
brew list --cask | grep -q font-jetbrains-mono-nerd-font && echo "OK  font cask"
```

Every line should print `OK`. Any `MISS` is a bug in the Brewfile — fix and re-run.

## Cross-reference

- MAPPING.md rows 1–2, 9–28, 32 — every tool installed here has a mapping row with its config path and gotchas.
