# Brief 04 — Terminal emulator (Ghostty) and multiplexer (Zellij)

**Goal**: Ghostty + Zellij with the same theme, font, keybinds as the Linux box.

## Steps

### 1. Ghostty first launch

Ghostty was installed as a cask in brief 01. First launch triggers Gatekeeper — approve in System Settings → Privacy & Security if macOS blocks it.

```bash
open -a Ghostty
```

### 2. Ghostty config

Ghostty reads config from **two** locations on macOS:

1. `~/.config/ghostty/config` (XDG — same as Linux)
2. `~/Library/Application Support/com.mitchellh.ghostty/config` (macOS-native)

**Both are read**, and the Application Support file **wins** if it exists. Recommendation: put the config only at the XDG path so a stray Application Support file doesn't silently override it.

Stow or copy:

```bash
# If Linux dotfiles cloned:
cd ~/dotfiles && stow ghostty

# Or verbatim copy:
mkdir -p ~/.config/ghostty
cp ~/dotfiles-mac/reference-configs/ghostty/config ~/.config/ghostty/config

# Ensure the Application Support file doesn't exist:
rm -f "$HOME/Library/Application Support/com.mitchellh.ghostty/config"
```

Reload Ghostty config with `Cmd+Shift+,` (macOS binding — not `Ctrl+Shift+,` like Linux).

### 3. Ghostty macOS-specific settings

The Linux config already sets font, theme, padding, etc. A couple of macOS-only options are worth adding to the config on Mac:

```
# Treat Option as Meta so Alt-based keybinds (fzf's Alt-C, zellij's Alt-nav) work.
# Not needed on Linux; macOS eats Option for special chars by default.
macos-option-as-alt = true
```

Add this line at the bottom of the config after copying it. Don't upstream it to the Linux repo — it's a no-op there but pollutes the file.

### 4. Zellij config

Stow or copy — same pattern as Ghostty:

```bash
# If Linux dotfiles cloned:
cd ~/dotfiles && stow zellij

# Or:
mkdir -p ~/.config/zellij/layouts
cp ~/dotfiles-mac/reference-configs/zellij/config.kdl               ~/.config/zellij/config.kdl
cp ~/dotfiles-mac/reference-configs/zellij/layouts/math-team.kdl    ~/.config/zellij/layouts/math-team.kdl
```

## Gotchas

- Ghostty on macOS needs macOS ≥13. Sequoia (15) and Tahoe (16) are both supported. If the target is macOS 12 or earlier, the cask install will fail — abort and upgrade.
- Zellij ships arm64 bottles; nothing exotic required. The `Ctrl-g` leader binding is fine on macOS — the OS doesn't reserve it.
- If any layout scripts reference `xclip` or `wl-copy`, swap for `pbcopy`. Grep the layout files:
  ```bash
  grep -rE 'xclip|wl-copy' ~/.config/zellij/layouts/
  ```
  Currently `math-team.kdl` has no such references, but check after any layout is added.

## Verify

```bash
# Ghostty (visual check):
# - Open a new window
# - Font renders JetBrainsMono Nerd Font glyphs (test with `echo -e '  '` — should show nerd icons, not boxes)
# - Theme is Catppuccin Mocha (dark, low-contrast, warm)

# Zellij:
zellij --version                          # 0.44.1 or newer
zellij setup --check                      # health check
zellij attach --create test               # opens a session; Ctrl-g + d to detach
```

## Cross-reference

- MAPPING.md row 1 (Ghostty) and row 2 (Zellij) — see the "Load order Defaults → XDG → Application Support" note
- INVENTORY.md §1 and §2
