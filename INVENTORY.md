# Terminal setup inventory — Fedora 44 workstation

Snapshot taken 2026-07-05. Goal: exhaustive list of everything terminal-related
running on this box, so a future macOS/iOS/other-Linux replica has a single
reference sheet. Cross-platform compatibility notes are deferred — this doc is
just "what is on this machine, where does it live, what installed it."

---

## Layered picture (bottom up)

```
Ghostty                                  ← terminal emulator (window + font)
 └─ Zellij                               ← multiplexer (panes + tabs + sessions)
     └─ Zsh + zinit                      ← shell + plugin loader
         ├─ Starship                     ← prompt
         ├─ mise                         ← runtime version manager (node/python/rust)
         ├─ elan                         ← Lean toolchain manager
         ├─ fzf / zoxide                 ← fuzzy history + smart cd
         └─ Aliases → eza / bat / lazygit / btop
```

---

## 1. Terminal emulator

| Tool    | Version           | Binary          | Installed via | Config (stowed?) |
|---------|-------------------|-----------------|---------------|-----------------|
| Ghostty | 1.3.1-2.fc44      | `/usr/bin/ghostty` | dnf         | `~/.config/ghostty/config` — **regular file**, content matches repo but NOT symlinked |

Notes: GPU-accelerated. Font-family JetBrainsMono Nerd Font, size 13, theme
Catppuccin Mocha, 100 000-line scrollback, `copy-on-select`, no close prompt.

---

## 2. Multiplexer

| Tool   | Version | Binary                     | Installed via     | Config (stowed?) |
|--------|---------|----------------------------|-------------------|-----------------|
| Zellij | 0.44.1  | `~/.local/bin/zellij`      | manual binary     | `~/.config/zellij/config.kdl` — **stowed 2026-07-05** |

Extra files:
- `~/.config/zellij/layouts/math-team.kdl` — custom layout, stowed
- `~/.config/zellij/config.kdl.bak` — auto-generated on version bump, gitignored (`*.bak`)

Customizations: `Ctrl-g` as leader (replaces the default Ctrl-p/t/n stack), HJKL
pane nav, `s` for stacked panes, standard number keys for tab jumping.

---

## 3. Shell

| Tool | Version | Binary          | Installed via | Config (stowed?) |
|------|---------|-----------------|---------------|-----------------|
| Zsh  | 5.9     | `/usr/bin/zsh`  | dnf           | `~/.zshrc` — **stowed** |

Plugin manager: **zinit** — sourced from `~/.local/share/zinit/zinit.git`.

Plugins loaded in order (order matters — syntax-highlighting must be last):
1. `zsh-users/zsh-completions`
2. `Aloxaf/fzf-tab`
3. `zsh-users/zsh-autosuggestions`
4. `zsh-users/zsh-syntax-highlighting`

History: 50k in-memory + 50k on-disk, `HIST_IGNORE_ALL_DUPS`, `SHARE_HISTORY`,
`INC_APPEND_HISTORY`.

Portability-worth-noting env tweaks:
- `NODE_OPTIONS=--dns-result-order=ipv4first` — ISP has no working global IPv6.
- `setopt interactive_comments` — paste annotated snippets without `#` errors.
- `git init` blocked in `$HOME` — guard against tracking dotfiles/secrets by accident.
- `secret NAME api/path` — helper that injects a `pass` secret without leaking name to history.

---

## 4. Prompt

| Tool     | Version | Binary                    | Installed via    | Config (stowed?) |
|----------|---------|---------------------------|------------------|-----------------|
| Starship | 1.25.0  | `~/.local/bin/starship`   | manual binary    | `~/.config/starship.toml` — **stowed** |

Base: Tokyo Night preset. Powerline segments left-to-right: distro badge →
directory (3-level truncation, icons for Documents/Downloads/Music/Pictures) →
git branch + status → nodejs/rust/golang/php version → clock (HH:MM). Prompt
character on line 2.

---

## 5. Runtime version managers

| Tool | Binary                | Installed via | Config (stowed?) | Manages |
|------|-----------------------|---------------|-----------------|---------|
| mise | `~/.local/bin/mise`   | manual binary | `~/.config/mise/config.toml` — **regular file**, content matches repo but NOT symlinked | `node lts (24.15.0)`, `python 3.13.13`, `rust stable` |
| elan | `~/.elan/bin/elan`    | manual (Lean install script) | none | Lean 4: `lake`, `lean`, `leanc`, `leanchecker`, `leanmake`, `leanpkg` |

`~/.elan/bin` is prepended to PATH by `.zshrc` so mise-managed rust and
elan-managed Lean tools coexist.

---

## 6. Editor

| Tool   | Version   | Binary          | Installed via | Config (stowed?) |
|--------|-----------|-----------------|---------------|-----------------|
| Neovim | 0.12.2    | `/usr/bin/nvim` | dnf           | `~/.config/nvim/` — **stowed**, LazyVim starter unmodified |

Files under `~/.config/nvim/`: `init.lua`, `lua/config/{autocmds,keymaps,lazy,options}.lua`,
`lua/plugins/example.lua`, `stylua.toml`, `lazy-lock.json`, `.neoconf.json`.

---

## 7. CLI utilities — view / search / navigate

| Tool     | Version   | Binary          | Installed via | Config | Aliased in `.zshrc` as |
|----------|-----------|-----------------|---------------|--------|-----------------------|
| bat      | 0.26.1    | `/usr/bin/bat`  | dnf           | none   | `cat` (via `bat --paging=never`) |
| eza      | dnf       | `/usr/bin/eza`  | dnf           | none   | `ls`, `ll`, `la`, `tree` |
| fd-find  | dnf       | `/usr/bin/fd`   | dnf           | none   | (used raw as `fd`) |
| ripgrep  | 14.1.1    | `/usr/bin/rg`   | dnf           | none   | (used raw as `rg`) |
| fzf      | 0.61.1    | `/usr/bin/fzf`  | dnf           | none   | wired via `source <(fzf --zsh)` → Ctrl-R history, Ctrl-T files, Alt-C dirs |
| zoxide   | dnf       | `/usr/bin/zoxide` | dnf         | none   | initialized as `cd`; `_ZO_DOCTOR=0` silences false-positive warning |
| tealdeer | dnf       | `/usr/bin/tldr` | dnf           | none   | (used raw as `tldr`) |
| jq       | dnf       | `/usr/bin/jq`   | dnf           | none   | (used raw) |
| btop     | dnf       | `/usr/bin/btop` | dnf           | `~/.config/btop/btop.conf` — **NOT stowed** (customized 10 KB config exists) | `top` |

---

## 8. Git tools

| Tool     | Version               | Binary                   | Installed via | Config | Notes |
|----------|-----------------------|--------------------------|---------------|--------|-------|
| git      | system                | `/usr/bin/git`           | dnf           | `~/.gitconfig` — 27 lines, **NOT stowed** (per-machine per README) | Global identity set to Daniel Buenrostro / buenrostrozd@outlook.com |
| gh       | 2.94.0 (2026-06-11)   | `/usr/bin/gh`            | dnf           | `~/.config/gh/{config.yml,hosts.yml}` — auth tokens, **NOT stowed** | Authed as `dangoodface`; used by github MCP + Copilot MCP |
| lazygit  | master @ 457f160      | `~/.local/bin/lazygit`   | manual binary | `~/.config/lazygit/config.yml` — **empty file**, no customization | Aliased `lg` in `.zshrc` |

---

## 9. Secrets

| Tool | Version   | Binary         | Installed via | Config / data | Notes |
|------|-----------|----------------|---------------|---------------|-------|
| pass | dnf       | `/usr/bin/pass` | dnf          | `~/.password-store/` — **separate private repo** (`dangoodface/password-store`) | Uses `secret NAME path` helper from `.zshrc` to avoid history leak |
| gpg  | 2.4.9     | `/usr/bin/gpg` | dnf           | `~/.gnupg/` — key `buenrostrozd@outlook.com` imported per machine | Required for `pass` decryption |

---

## 10. Update / maintenance

| Tool     | Version | Binary                  | Installed via     | Purpose |
|----------|---------|-------------------------|-------------------|---------|
| topgrade | cargo   | `~/.cargo/bin/topgrade` | `cargo install`   | Runs every package manager on the box (dnf, cargo, mise, npm, pip, rustup) |
| stow     | 2.4.1   | `/usr/bin/stow`         | dnf               | Symlinks dotfiles packages into `~` |

---

## 11. AI / Lex Publica pipeline binaries

| Tool                    | Binary                                | Installed via | Purpose |
|-------------------------|---------------------------------------|---------------|---------|
| realesrgan-ncnn-vulkan  | `~/.local/bin/realesrgan-ncnn-vulkan` | manual binary | Real-ESRGAN upscaler used by cover-art pipeline |
| slack-mcp-launcher      | `~/.local/bin/slack-mcp-launcher`     | manual script | Wrapper that reads `xoxc`/`xoxd` from `pass` and launches korotovsky/slack-mcp for Claude Code |
| claude                  | `~/.local/bin/claude` → `~/.local/share/claude/versions/2.1.201` | official installer | Claude Code CLI; config `~/.claude/settings.json` (**stowed**) |

---

## 12. Fonts

| Font                       | Version | Path                                       | Installed via |
|----------------------------|---------|--------------------------------------------|---------------|
| JetBrainsMono Nerd Font    | v3.4.0  | `~/.local/share/fonts/JetBrainsMono/`      | `~/dotfiles/scripts/install-jetbrainsmono.sh` |

Consumed by: Ghostty (`font-family = JetBrainsMono Nerd Font`).
Nerd Font glyphs are required by the Starship prompt icons and by LazyVim's UI.

---

## 13. Runtime system tweaks (P0 hardening, per project memory)

Not shell config but relevant to any replica: earlyoom + 16 GB btrfs swap +
tuned sysctls + `sysrq=1`. Set up 2026-05-17 to survive OOM/livelock. On a
fresh box these would need to be re-established via systemd/sysctl config.

---

## 14. Package-source summary

Where each tool actually comes from — useful when porting.

**dnf (Fedora 44 official / third-party)** — the boring "just install it" list:
`ghostty`, `zsh`, `neovim`, `bat`, `eza`, `fd-find`, `ripgrep`, `fzf`, `zoxide`,
`tealdeer`, `jq`, `btop`, `pass`, `gpg2`, `gh`, `stow`, `git`.

**Manual binaries dropped into `~/.local/bin`**:
`zellij`, `starship`, `lazygit`, `mise`, `claude`, `realesrgan-ncnn-vulkan`,
`slack-mcp-launcher`.

**cargo (rustup-managed at `~/.cargo/bin`)**: `topgrade`.

**mise-managed toolchains** (installed under `~/.local/share/mise/installs/`):
`node lts` (currently 24.15.0), `python 3.13` (currently 3.13.13), `rust stable`.

**elan-managed toolchain** (`~/.elan/bin/` — Lean 4 official installer):
`elan`, `lake`, `lean`, `leanc`, `leanchecker`, `leanmake`, `leanpkg`.

**Shell plugin manager**: `zinit` at `~/.local/share/zinit/zinit.git` — installs
the four zsh plugins listed in Section 3 on first shell start.

---

## 15. What's in the dotfiles repo vs on-disk only

**In `dangoodface/dotfiles` (stowed, symlinked from `~`)**:
`zsh`, `ghostty`, `zellij`, `starship`, `nvim`, `claude`, `mise` (nominally —
but on-disk copy is currently a regular file that happens to match the repo;
see gap below).

**On-disk only (never committed, per-machine or auth-bearing)**:
- `~/.gitconfig` — global git identity
- `~/.config/gh/{config.yml,hosts.yml}` — GitHub CLI auth token
- `~/.gnupg/` — GPG private keyring
- `~/.password-store/` — its own private repo (`dangoodface/password-store`)
- `~/.claude.json` — MCP OAuth tokens
- `~/.claude/credentials.json`, `~/.claude/sessions/`, `~/.claude/cache/` — runtime state

**On-disk only, but *could* be stowed and currently isn't** (opportunity list):
- `~/.config/mise/config.toml` — content matches repo, just not symlinked
- `~/.config/ghostty/config` — same story
- `~/.config/btop/btop.conf` — 10 KB customized, not in repo at all

**On-disk only, empty or nothing worth stowing**:
- `~/.config/lazygit/config.yml` — 0 bytes
- `~/.cache/zellij/*` — session state, always machine-local

---

## 16. Reproducibility gaps as of this snapshot

If you rebuilt the box from `dangoodface/dotfiles` today, you'd be missing:

1. **Binaries the repo assumes but doesn't install**: ghostty, zsh, neovim,
   starship, mise, zellij, lazygit, fzf, ripgrep, bat, eza, fd, zoxide, tealdeer,
   jq, btop, pass, gpg, gh, stow. No bootstrap script covers these; the README
   just says "install them yourself."
2. **elan / Lean toolchain** — required by the math-team project, not mentioned
   in dotfiles.
3. **`~/.local/bin` extras** — `realesrgan-ncnn-vulkan`, `slack-mcp-launcher`,
   `claude`, `topgrade` — no install path documented in the repo.
4. **P0 OOM hardening** — earlyoom + 16 GB swap + sysctls — sits at the OS
   level, would need re-doing.
5. **btop config** — 10 KB of tuning, not tracked anywhere.

A future replica project could turn this doc into a `bootstrap.sh`.
