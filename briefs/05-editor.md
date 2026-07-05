# Brief 05 — Editor (Neovim + LazyVim)

**Goal**: Neovim with the byte-identical LazyVim config from the Linux dotfiles.

Neovim was installed in brief 01. This brief handles the config.

## Steps

Stow or copy the LazyVim tree:

```bash
# Preferred (Linux dotfiles cloned):
cd ~/dotfiles && stow nvim

# Or verbatim copy:
mkdir -p ~/.config
cp -R ~/dotfiles-mac/reference-configs/nvim ~/.config/nvim
```

First launch:

```bash
nvim
```

LazyVim will bootstrap `lazy.nvim` and clone every plugin on first open. Watch for red error banners. On completion, `:q` to exit; second launch should be silent.

## Gotchas

- LazyVim uses `mason.nvim` to install external LSPs. Mason on Mac shells out to `curl` / `tar` / `unzip` — all present. BSD `tar` differs from GNU `tar` in obscure flags; in practice Mason handles this.
- Clipboard integration works out of the box via `pbcopy`/`pbpaste`. No `xclip`/`wl-clipboard` needed. If `:checkhealth clipboard` complains, ensure `pbcopy` is in PATH (`/usr/bin/pbcopy` — always present).
- The `lazy-lock.json` from Linux pins plugin commits. Copying it to Mac locks Mac to the same plugin versions — usually desired. If a plugin fails to build on Mac, either update its lock entry or `:Lazy update <plugin>`.

## Verify

```bash
nvim --version | head -1          # NVIM v0.10+ (Homebrew keeps this recent)
nvim +checkhealth +qa 2>&1 | tail -30
# Look for: no red errors in clipboard, treesitter, mason sections
```

Then open a `.py` or `.rs` file and confirm LSP kicks in (yellow-dot indicator in the status line, or `:LspInfo`).

## Cross-reference

- MAPPING.md row 12
- INVENTORY.md §6
- reference-configs/nvim/ — the target files
