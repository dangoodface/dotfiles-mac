# Target setup — what we're building

An Apple Silicon macOS replica of Daniel's Fedora 44 dev environment. Same terminal aesthetic, same tools, same muscle memory — using native macOS binaries (Homebrew + a handful of official installers).

Target OS: **macOS Sequoia 15 or Tahoe 16** on Apple Silicon (M-series). Not tested on Intel; not tested on ≤14.

## The aesthetic

| Surface | Look / behavior |
|---|---|
| **Terminal emulator** | **Ghostty** — same GPU-accelerated emulator as Linux, installed via Homebrew cask |
| **Multiplexer** | **Zellij** with the custom `Ctrl-g` leader keybinds copied verbatim from Linux |
| **Font** | JetBrainsMono Nerd Font v3.4.0+ — programming ligatures, full Nerd icon glyphs |
| **Theme** | Catppuccin Mocha (Ghostty), Tokyo Night palette (Starship prompt) |
| **Prompt** | Starship custom format — segmented bar with directory + git status + runtime versions (Node/Rust/Go/PHP) + clock |
| **Editor** | Neovim with LazyVim starter — same plugin set, same keymaps |

## The toolchain

Every tool ships with a Homebrew formula or cask unless flagged otherwise. See `MAPPING.md` for the row-by-row install commands and config paths.

| Category | Tool | macOS install |
|---|---|---|
| Terminal emulator | **Ghostty** | `brew install --cask ghostty` |
| Multiplexer | **Zellij** | `brew install zellij` |
| Shell | System zsh 5.9 (optional: `brew install zsh` for updates) | built-in |
| Shell plugin manager | **zinit** | upstream one-liner installer |
| Shell plugins | zsh-completions, fzf-tab, zsh-autosuggestions, zsh-syntax-highlighting | managed by zinit |
| Prompt | **Starship** | `brew install starship` |
| Runtime version managers | **mise** (node/python/rust), **elan** (Lean 4) | `brew install mise` + official elan installer |
| Editor | **Neovim** + LazyVim starter | `brew install neovim` + copy from reference-configs |
| CLI utilities | bat, eza, fd, ripgrep, fzf, zoxide, tealdeer, jq, btop | `brew install …` (each) |
| Git tooling | git, gh, lazygit | `brew install git gh lazygit` |
| Secrets | pass + gnupg + **pinentry-mac** (new on Mac) | `brew install pass gnupg pinentry-mac` |
| Update helpers | topgrade, stow | `brew install topgrade stow` |
| GNU userland (for portable scripts) | coreutils, findutils, gnu-sed, grep, gawk | `brew install …` |
| Font | JetBrainsMono Nerd Font | `brew install --cask font-jetbrains-mono-nerd-font` |
| Claude Code CLI | claude | official installer script |
| AI upscaler | realesrgan-ncnn-vulkan | direct download from GitHub releases (no Homebrew formula) |
| Custom scripts | slack-mcp-launcher | copy verbatim from `~/.local/bin` (audit for BSD-vs-GNU) |

## The workflow contract

Once bootstrapped, Daniel should be able to:

1. **Open Ghostty**, see the Catppuccin Mocha theme + JetBrainsMono Nerd Font + starship prompt with directory, git status, runtime versions.
2. **Launch `zellij`** with `Ctrl-g` leader, HJKL pane nav, `s` for stacked panes — all keybinds identical to Linux.
3. **Run the same aliases** (`ls` → eza, `cat` → bat, `lg` → lazygit, `cd <dir>` → zoxide-aware, `top` → btop, `tldr` → tealdeer).
4. **Open Neovim**, get the same LazyVim experience — same plugins, same keymaps, same colorscheme.
5. **Run `claude`** and have Claude Code work with the same permissions allowlist (byte-identical settings.json).
6. **Switch between projects** and have `mise` auto-switch Node/Python/Rust versions per `mise.toml`.
7. **Use `git` + `gh`** with the same identity and authentication (identity set per-machine).
8. **`pass foo/bar`** unlocks with the imported GPG key via the native `pinentry-mac` dialog.
9. **`secret NAME api/path`** helper injects secrets from `pass` into env vars without history leak, same as Linux.

## What's deliberately scoped out

- **P0 memory hardening.** Fedora runs earlyoom + tuned swap + sysctls to survive OOM livelock. macOS uses jetsam + compressed memory + dynamic swap — no user config needed.
- **The Linux fonts installer script.** The Homebrew cask replaces it. Do not run `install-jetbrainsmono.sh` on Mac; it writes to `~/.local/share/fonts/` (Linux) and calls `fc-cache` (nonexistent on Mac).
- **`~/.gitconfig`.** Per-machine; user sets identity manually.
- **`~/.claude.json`, credentials, sessions, cache.** Auth-bearing runtime state; not stowed by design.
- **MCP server re-registration.** Interactive per-machine step; not automated.

## Design constraints (load-bearing)

1. **Homebrew is the base.** Apple Silicon prefix `/opt/homebrew`. No Nix, no MacPorts, no pkgsrc.
2. **`.zshrc` byte-identical to Linux.** The Linux `~/.zshrc` should stow onto Mac unchanged. If a section absolutely needs OS-gating, use `if [[ "$OSTYPE" == darwin* ]]`.
3. **Prefer stow over hand-copy.** Same GNU Stow pattern as the Linux repo — clone dotfiles-mac's `reference-configs/` shape (or clone the Linux dotfiles repo directly and stow from there — recommended).
4. **Native GPG dialog.** Install `pinentry-mac` and wire it in `~/.gnupg/gpg-agent.conf`. Do not use the TTY pinentry — it's a bad UX in Ghostty.
5. **Reversible.** Nothing should overwrite existing user data. If the target Mac has an existing `~/.zshrc` / `~/.config/nvim/` / etc., back it up before symlinking.
6. **Fail loudly.** A missing tool is an error, not a silent skip.
7. **No fake progress.** If a step requires interactive input (GPG import, `gh auth login`, `chsh`), stop and ask Daniel — don't paper over with a placeholder.

## Verification: the "feels like Daniel's Linux box" test

The implementing Claude should not declare done until:

- Every command in `briefs/99-verify.md` passes.
- Ghostty renders the Catppuccin theme + JetBrains Nerd Font with no missing glyphs.
- Zellij starts, `Ctrl-g` engages the leader, HJKL moves focus.
- Starship prompt shows on a new shell in <1s, all segments render.
- `nvim` opens, LazyVim sync finishes clean, no missing plugins.
- `pass ls` decrypts against the imported GPG key via `pinentry-mac`.
- `claude --version` succeeds and `~/.claude/settings.json` matches the Linux copy.

See `briefs/99-verify.md` for the full checklist.
