# Brief 02 — Shell (zsh + zinit + plugins) and prompt (Starship)

**Goal**: make a new terminal window open zsh with the same Fedora prompt, aliases, plugins, and helpers.

## Approach

The Linux `~/.zshrc` is meant to work unchanged on Mac. The plan is:

1. Install zinit via the **upstream one-liner** (not the Homebrew formula) so `zinit.zsh` lives at the same path as on Fedora (`~/.local/share/zinit/zinit.git/zinit.zsh`).
2. Symlink `reference-configs/zsh/zshrc` → `~/.zshrc` via stow, or copy verbatim.
3. Symlink `reference-configs/starship/starship.toml` → `~/.config/starship.toml` similarly.
4. Verify plugin auto-install on first shell start.

## Steps

### 1. Install zinit (upstream one-liner)

```bash
if [[ ! -d "$HOME/.local/share/zinit/zinit.git" ]]; then
  bash -c "$(curl -fsSL https://raw.githubusercontent.com/zdharma-continuum/zinit/HEAD/scripts/install.sh)"
fi
```

The installer clones zinit into `~/.local/share/zinit/zinit.git/` and prints a snippet you can ignore — the `.zshrc` from `reference-configs/` already handles sourcing.

### 2. Stow the zsh + starship configs

Preferred: clone the Linux dotfiles repo and stow directly (guarantees byte-parity).

```bash
if [[ ! -d "$HOME/dotfiles" ]]; then
  git clone https://github.com/dangoodface/dotfiles "$HOME/dotfiles"
fi
cd "$HOME/dotfiles"
stow zsh starship
```

Alternative (if the user doesn't want two repos on disk): copy from this repo's `reference-configs/`:

```bash
cp ~/dotfiles-mac/reference-configs/zsh/zshrc         ~/.zshrc
mkdir -p ~/.config
cp ~/dotfiles-mac/reference-configs/starship/starship.toml ~/.config/starship.toml
```

### 3. First-shell verification

Open a new Ghostty window (or `exec zsh -l`). On first launch:
- zinit auto-clones the 4 plugins into `~/.local/share/zinit/plugins/`
- Starship should show the Tokyo Night powerline prompt
- Any missing font glyphs indicate the Nerd Font cask isn't visible to Ghostty — check `briefs/04-terminal-and-multiplexer.md` for the Ghostty font setting.

## Gotchas

- If you took `brew install zinit` instead of the upstream installer, the source line in `.zshrc` points to the WRONG path. Either delete the brew formula (`brew uninstall zinit`) and re-run the one-liner, or fork the source line — the byte-identical option is the upstream installer.
- macOS starts Ghostty as a **login shell**, so `~/.zprofile` runs before `~/.zshrc`. Homebrew's `brew shellenv` from brief 00 lives there — fine. But if the Linux `.zshrc` mutates PATH assuming interactive-only, the same PATH mutation runs on Mac (still correct, just runs later).
- The `_ZO_DOCTOR=0` workaround in `.zshrc` is unnecessary on the current zoxide 0.10.x Homebrew build — but harmless. Leave it in place so the `.zshrc` stays cross-platform.

## Verify

```bash
# In a fresh shell:
echo "$SHELL"           # /bin/zsh (or /opt/homebrew/bin/zsh if user ran chsh)
zsh --version           # zsh 5.9 or newer
starship --version      # 1.25.0 or newer
# Prompt segments should show without ? glyphs.
# Verify plugin load:
zinit list 2>&1 | grep -qE 'completions|fzf-tab|autosuggestions|syntax-highlighting' && echo OK
```

## Cross-reference

- MAPPING.md rows 3–9 (Zsh + zinit + 4 plugins + Starship)
- MAPPING.md "Behavioral porting notes → zinit + the 4 plugins" — confirms all four work unchanged on zsh 5.9.
- reference-configs/zsh/zshrc — the target file
- reference-configs/starship/starship.toml — the target file
