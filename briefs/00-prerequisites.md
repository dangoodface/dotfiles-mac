# Brief 00 — Prerequisites

**Goal**: get Xcode Command Line Tools and Homebrew installed. Everything else builds on these two.

## Steps

1. **Xcode Command Line Tools**
   ```bash
   xcode-select --install
   ```
   Triggers a GUI dialog. Wait for it to finish before continuing. Skippable
   if `xcode-select -p` already prints a path.

2. **Homebrew** (official installer)
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

3. **Load brew into the current shell** (Apple Silicon prefix)
   ```bash
   eval "$(/opt/homebrew/bin/brew shellenv)"
   ```

4. **Persist the shellenv** so future shells inherit it:
   ```bash
   grep -q 'brew shellenv' "$HOME/.zprofile" 2>/dev/null || \
     echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> "$HOME/.zprofile"
   ```

## Gotchas

- Apple Silicon prefix is `/opt/homebrew`. Intel is `/usr/local`. If you see
  `/usr/local` in `brew --prefix` on a supposedly Apple Silicon Mac, you're
  running Rosetta — abort and re-run in a native arm64 shell.
- If Homebrew already exists, `brew update` before the Brewfile in brief 01.

## Verify

```bash
brew --version    # should print >=4.3.0 (May 2024 or later — the cask-fonts merge)
brew --prefix     # should print /opt/homebrew on Apple Silicon
xcode-select -p   # should print a valid path
```

## Cross-reference

- MAPPING.md — "Suggested `bootstrap.sh` sketch → Phase 1"
- The Homebrew 4.3.0 release notes are why we don't need `brew tap homebrew/cask-fonts` for the JetBrainsMono cask later.
