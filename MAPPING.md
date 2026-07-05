# Terminal setup — Fedora 44 → macOS mapping

Planning doc, 2026-07-05. Source: `~/terminal-setup-inventory.md` (Fedora 44
snapshot). Target: Apple Silicon Mac, current release (Sequoia 15 or Tahoe 16).
Homebrew (`brew`) is assumed as the base package manager; install with the
official `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
one-liner if the machine is fresh. On Apple Silicon Homebrew's prefix is
`/opt/homebrew` (not `/usr/local` — that's the Intel path).

This doc is a mapping only. It does not modify the dotfiles repo or the source
inventory.

---

## Legend

- **Availability**: `yes` = same tool, same name; `different-name` = same tool
  but Homebrew names it differently; `partial` = works but with caveats or
  reduced feature set; `no` = no macOS equivalent, need a substitute.
- **Install source**: preferred command. Order of preference is Homebrew
  formula → cask → mise/asdf → cargo → official installer → direct download.
- **Config path**: where the tool reads config on macOS. Most XDG-aware tools
  keep reading `~/.config/…` on Mac, but a few use `~/Library/…` — flagged
  when so.
- **Gotcha**: quirks specific to macOS (permission dialogs, missing kernel
  features, GNU-vs-BSD differences, keychain/clipboard integration, etc.).

---

## Tool mapping table

| # | Tool | Available on macOS? | Recommended install source | Config path on macOS | macOS-specific gotchas |
|---|------|---------------------|----------------------------|----------------------|------------------------|
| 1 | Ghostty | yes | `brew install --cask ghostty` (macOS ≥13 required; Sequoia/Tahoe both supported) | `~/.config/ghostty/config` (XDG) **and** `~/Library/Application Support/com.mitchellh.ghostty/config` — both are read. Load order is Defaults → XDG → Application Support, later wins. Keep the XDG path so the same file the Linux box uses works, but be aware an Application-Support file would silently override it. | Cask install ships a signed `.app` bundle in `/Applications`; first launch triggers Gatekeeper. Enable "Use option as meta key" in settings if you want Alt-based bindings (macOS eats Option by default for special chars). No `/etc/ghostty` on macOS. |
| 2 | Zellij | yes | `brew install zellij` (formula ships arm64 bottles) | `~/.config/zellij/config.kdl` and `~/.config/zellij/layouts/*.kdl` — same as Linux. | None of significance. `pbcopy`/`pbpaste` are already the default macOS clipboard tools; if any layout scripting uses `xclip`/`wl-copy` swap it out. Ctrl-g leader is fine — macOS doesn't reserve it. |
| 3 | Zsh | yes (**different version**) | `brew install zsh` recommended; the system `/bin/zsh` (Sequoia ships 5.9, Tahoe likely 5.9+) works too. Brew's version is on a much shorter update cadence. | `~/.zshrc`, `~/.zshenv`, `~/.zprofile` — same as Linux. | macOS default login shell has been zsh since Catalina (2019); no `chsh` needed unless you install Homebrew's zsh (then run `chsh -s /opt/homebrew/bin/zsh` and add `/opt/homebrew/bin/zsh` to `/etc/shells`). Terminal.app/Ghostty start zsh as a **login** shell, so `~/.zprofile` runs — the Linux box's login-vs-interactive split may need attention. |
| 4 | zinit | yes | Option A (recommended for parity with Linux box): the upstream one-liner `bash -c "$(curl -fsSL https://raw.githubusercontent.com/zdharma-continuum/zinit/HEAD/scripts/install.sh)"` — installs to `~/.local/share/zinit/zinit.git/zinit.zsh`, identical to Fedora. Option B: `brew install zinit`, then source `$HOMEBREW_PREFIX/opt/zinit/zinit.zsh` instead. | If Option A: `~/.local/share/zinit/zinit.git/zinit.zsh` (same as Linux — `.zshrc` needs no change). If Option B: `/opt/homebrew/opt/zinit/zinit.zsh` (different — `.zshrc` source line must change). | Option A is the drop-in port; keeps `.zshrc` byte-identical. Option B gets you `brew upgrade` handling but requires forking the source line per-OS. Both work under macOS's zsh 5.9. |
| 5 | zsh-users/zsh-completions | yes (loaded by zinit) | Managed by zinit; no separate install. | n/a — plugin lives under `~/.local/share/zinit/plugins/…` | None. Pure zsh, works on zsh 5.9 (macOS default). |
| 6 | Aloxaf/fzf-tab | yes (loaded by zinit) | Managed by zinit; no separate install. | n/a | Requires fzf on PATH — brew formula covers it. |
| 7 | zsh-users/zsh-autosuggestions | yes (loaded by zinit) | Managed by zinit; no separate install. | n/a | None. |
| 8 | zsh-users/zsh-syntax-highlighting | yes (loaded by zinit) | Managed by zinit; must remain last in the load order. | n/a | None. |
| 9 | Starship | yes | `brew install starship` | `~/.config/starship.toml` — same as Linux. `STARSHIP_CONFIG` env var can override. | Init line stays `eval "$(starship init zsh)"`. Distro badge segment: on macOS Starship renders the Apple logo (or "󰀵" glyph) instead of the Fedora badge — that's automatic, no config change. Nerd Font required (installed below). |
| 10 | mise | yes | `brew install mise` (preferred) or the same `curl` installer to `~/.local/bin/mise`. | `~/.config/mise/config.toml` — same as Linux. | Shell activation is `eval "$(mise activate zsh)"`, identical. On Apple Silicon, `mise` installs arm64 binaries by default; if you ever need Rosetta for a specific runtime, set `arch: x86_64` per-tool. |
| 11 | elan (Lean 4 toolchain manager) | yes | Official installer: `curl -sSf https://elan.lean-lang.org/elan-init.sh \| sh` (still the canonical route; there is no Homebrew formula). | `~/.elan/` — same as Linux. Bin at `~/.elan/bin/`, so the existing `.zshrc` PATH prepend works unchanged. | On Apple Silicon, Lean 4 has native arm64 releases (as of late 2024); elan pulls the right one. First `elan default stable` will still take several minutes to download the toolchain. |
| 12 | Neovim + LazyVim | yes | `brew install neovim`. LazyVim starter is a `~/.config/nvim/` template — copy from dotfiles, don't reinstall. | `~/.config/nvim/` — same as Linux. LazyVim state at `~/.local/share/nvim/`, `~/.local/state/nvim/`, `~/.cache/nvim/` — all XDG, all identical. | Some LazyVim extras (`mason` LSP installer) shell out to `curl`/`unzip`/`tar` — these exist on macOS but BSD `tar` differs from GNU `tar` in obscure flag cases (rare in practice for Mason). Clipboard integration works out of the box via `pbcopy`/`pbpaste` — no `xclip`/`wl-clipboard` needed. |
| 13 | bat | yes | `brew install bat` | `~/.config/bat/config` (XDG) — same as Linux. | None. Bottle available for arm64. |
| 14 | eza | yes | `brew install eza` (arm64 bottles for Sequoia and Tahoe) | `~/.config/eza/theme.yml` if used — XDG path, same as Linux. | None. Drop-in replacement. |
| 15 | fd (fd-find) | yes | `brew install fd` (**note the formula name is `fd`, not `fd-find`** — Fedora renames the binary to avoid clashing with another `fd`, Homebrew doesn't) | none by default | Binary is `fd`, same as Linux. If the `.zshrc` or scripts anywhere use the Fedora-only fallback `fdfind`, they'll break — remove that alias. |
| 16 | ripgrep | yes | `brew install ripgrep` | `~/.config/ripgrep/ripgreprc` if `RIPGREP_CONFIG_PATH` is set — same as Linux. | None. |
| 17 | fzf | yes | `brew install fzf` then run `$(brew --prefix)/opt/fzf/install --key-bindings --completion --no-update-rc` (or skip the installer and keep using `source <(fzf --zsh)` which is what the current `.zshrc` does — that still works). | none by default | Ctrl-R/Ctrl-T/Alt-C key bindings work identically. Alt-C requires the terminal to send Option-as-Meta; enable in Ghostty settings. |
| 18 | zoxide | yes | `brew install zoxide` (arm64 bottles for Sonoma/Sequoia/Tahoe; v0.10.0 current stable) | `~/.config/zoxide/db.zo` (data) — same as Linux. | The `_ZO_DOCTOR=0` workaround originated with an older `zoxide doctor` false-positive; on the current 0.10.x Homebrew build the doctor is quieter but keeping the env var is harmless. Init line `eval "$(zoxide init zsh --cmd cd)"` unchanged. |
| 19 | tealdeer (tldr) | yes | `brew install tealdeer` (installs binary `tldr`, same as Fedora) | `~/.config/tealdeer/config.toml` — same as Linux. Cache at `~/.cache/tealdeer/`. | Run `tldr --update` after install to seed the cache. No macOS-specific quirks. |
| 20 | jq | yes | `brew install jq` | none | None. Bottle available. |
| 21 | btop | yes | `brew install btop` | `~/.config/btop/btop.conf` — same as Linux. | Some metrics are unavailable or approximated on macOS: GPU stats depend on the sensor; per-process file-descriptor counts require running btop with elevated privileges (skip; the default view is fine). The 10 KB customized `btop.conf` will need portability review — theme + layout settings port; anything referencing Linux-only devices won't. Copy the file as-is, launch btop, tweak what looks wrong. |
| 22 | git | yes | `brew install git` (recommended over the Xcode Command Line Tools stub) | `~/.gitconfig`, `~/.config/git/config` — same as Linux. | First run of any git command on a fresh Mac prompts to install Xcode CLT if not already there; Homebrew brings its own git and doesn't need CLT for git itself. Keep `~/.gitconfig` per-machine as the current README dictates. |
| 23 | gh (GitHub CLI) | yes | `brew install gh` | `~/.config/gh/{config.yml,hosts.yml}` — same as Linux. | `gh auth login` on Mac uses the browser flow; the resulting `hosts.yml` still lives at the XDG path (not `~/Library/…`). Keychain-backed credential storage available via `gh auth setup-git` if desired. |
| 24 | lazygit | yes | `brew install lazygit` (arm64 bottles for Sonoma/Sequoia/Tahoe; v0.63.0 current) | `~/.config/lazygit/config.yml` — same as Linux. **Note**: some older docs point at `~/Library/Application Support/lazygit/` — that's only if `XDG_CONFIG_HOME` is unset **and** the user chose the macOS-native location. Setting `XDG_CONFIG_HOME=~/.config` in `.zshenv` keeps parity with Linux. | None significant. |
| 25 | pass | yes | `brew install pass` (pulls in `gnupg` as a dependency) | `~/.password-store/` — same as Linux, no `~/Library` involved. | Works identically. `pass -c` copies to `pbpaste`-compatible clipboard via `pbcopy` (pass detects the platform). GPG pinentry: install `brew install pinentry-mac` for a native macOS pinentry dialog and set `pinentry-program /opt/homebrew/bin/pinentry-mac` in `~/.gnupg/gpg-agent.conf`. |
| 26 | gnupg (gpg) | yes | `brew install gnupg` (formula name `gnupg`, provides `gpg`, `gpg2`, `gpgconf`; arm64 bottles for Sonoma/Sequoia/Tahoe) | `~/.gnupg/` — same as Linux. | GPG agent runs as a launchd user agent (managed by Homebrew's postinstall). Import the private key with `gpg --import` from a secure transfer, then `gpg --edit-key … trust` to mark ultimately-trusted. Pair with `pinentry-mac` (see above) for a usable password prompt. |
| 27 | topgrade | yes | `brew install topgrade` (avoid `cargo install` unless you specifically want the head build — the Homebrew bottle is fine) | `~/.config/topgrade.toml` — same as Linux. | Topgrade auto-detects macOS and enables Mac-specific steps: Homebrew, App Store apps via `mas`, `softwareupdate` (system updates). Disable steps you don't want in `topgrade.toml`. |
| 28 | stow (GNU Stow) | yes | `brew install stow` | Uses source dir and target dir passed on CLI — no config file. | Works identically. GNU stow (not a BSD reimplementation) — same flags. |
| 29 | realesrgan-ncnn-vulkan | partial | **No Homebrew formula.** Download the macOS arm64 build from the upstream GitHub releases (xinntao/Real-ESRGAN-ncnn-vulkan), unzip into `~/.local/bin/`. | none | The Vulkan backend on Apple Silicon runs via **MoltenVK** (Vulkan-over-Metal). Upstream ships a Mac build that bundles what it needs. First run: Gatekeeper will quarantine the binary — run `xattr -d com.apple.quarantine ~/.local/bin/realesrgan-ncnn-vulkan` or right-click → Open once. Performance on M-series is very good (Metal-backed). |
| 30 | slack-mcp-launcher | yes | Custom bash script; copy from `~/.local/bin/` verbatim. Depends on `pass` (installed above) + the korotovsky slack-mcp binary. | Reads `xoxc`/`xoxd` from `pass` (same as Linux) — no macOS-specific config. | Being a bash script, it ports directly. Audit the script for GNU-vs-BSD tool differences: `readlink -f` (macOS lacks it — use `readlink` alone or `perl -MCwd -e 'print Cwd::abs_path'`), any `sed -i` (macOS `sed -i` requires an explicit backup suffix — `sed -i ''` on macOS vs `sed -i` on Linux), and `grep -P` (BSD grep lacks Perl regex — use `grep -E` or install `brew install grep`). |
| 31 | claude (Claude Code CLI) | yes | Official installer (Anthropic ships a Mac installer): `curl -fsSL https://claude.ai/install.sh \| bash`, or download the Mac binary from Anthropic's docs. Installs to `~/.local/bin/claude → ~/.local/share/claude/versions/…`, identical layout to Linux. | `~/.claude/settings.json` (stowed), `~/.claude.json` (per-machine OAuth), `~/.claude/credentials.json`, `~/.claude/sessions/`, `~/.claude/cache/` — all under `~/.claude/`, same as Linux. | None specific — the CLI is cross-platform. Ghostty on macOS renders Claude Code's TUI identically. Keychain isn't used for credentials; they stay in `~/.claude/credentials.json` (mode 600). |
| 32 | JetBrainsMono Nerd Font v3.4.0 | yes (**different install path**) | `brew install --cask font-jetbrains-mono-nerd-font` — available in the default Homebrew cask tap (the old `homebrew/cask-fonts` tap was deprecated in Homebrew 4.3.0 / May 2024 and its casks moved into `homebrew/cask`; no `brew tap` needed). | `~/Library/Fonts/JetBrainsMonoNerdFont-*.ttf` — **different from Linux** (`~/.local/share/fonts/`). Font Book and any macOS app auto-discover it. | The custom installer script `~/dotfiles/scripts/install-jetbrainsmono.sh` should be replaced on Mac by the Homebrew cask — don't run the bash script on Mac unless you rewrite the install path (`~/.local/share/fonts/` → `~/Library/Fonts/`) and drop the `fc-cache -f` line (macOS uses ATS/CoreText, no fontconfig cache). Simplest: gate the script with `if [[ "$OSTYPE" != darwin* ]]; then …` and let Homebrew handle Mac. |
| 33 | earlyoom + swap + sysctls + sysrq (Section 13 hardening) | **no** — see "What doesn't port" below. | — | — | macOS has its own memory management (jetsam + compressed memory + swapfiles); no user-installable equivalent needed. |

---

## Behavioral porting notes — `.zshrc` audit

The Fedora `.zshrc` (Section 3 of the inventory) has a handful of behaviors
that need per-item review before it lands on a Mac.

### `NODE_OPTIONS=--dns-result-order=ipv4first`

**Keep it.** This env var tells Node's resolver to prefer A records over AAAA;
it's runtime-side, not ISP-side. If Daniel's ISP still has broken global IPv6
on the Mexico line (the reason the flag exists), the same failure mode will
hit any Node process on the Mac. macOS's own system resolver has different
happy-eyeballs behavior than Linux's `getaddrinfo`, but Node bypasses the
system stack for its own resolver in some paths — so the flag is still the
right belt-and-braces move.

Consider tightening to only Node ≥18 (where the flag was introduced) if any
older Node runs on the Mac.

### `git init` blocked in `$HOME`

**Ports as-is.** It's a pure zsh guard around `$PWD`. macOS `$HOME` is
`/Users/dan` (or similar) instead of `/home/dangoodface` — the guard reads
`$HOME` dynamically, so the check works unchanged. No syscall differences at
play.

### `secret NAME api/path` helper

**Ports as-is provided `pass` + `gpg` are installed.** Homebrew's `pass` and
`gnupg` cover both. Verify with `pass ls` after importing the GPG key. On the
first run of `pass -c`, macOS may pop a "Terminal wants to control System
Events" or clipboard dialog — one-time approval.

If the helper shells out to `wl-copy` or `xclip` anywhere (it shouldn't per
the inventory, but worth grepping) swap to `pbcopy`.

### zinit + the 4 plugins

**All four work on macOS's default zsh 5.9 unchanged.** `zsh-completions`,
`fzf-tab`, `zsh-autosuggestions`, `zsh-syntax-highlighting` are pure zsh
scripts with no OS calls. The order requirement (syntax-highlighting last)
still applies. If you took the Homebrew-installed zinit path instead of the
one-liner, remember to change the source line in `.zshrc` — otherwise the
byte-identical file works.

### `_ZO_DOCTOR=0`

The underlying `zoxide doctor` warning that motivated this env var was a
false-positive when zoxide detected a fresh install with an empty database.
On zoxide 0.10.x (the current Homebrew stable), the doctor is quieter and
this workaround is no longer required — but leaving it in place is harmless
and keeps the `.zshrc` OS-agnostic.

### Login-vs-interactive split

macOS Terminal.app and Ghostty on macOS both start zsh as a **login** shell
by default; Linux Ghostty starts it as an interactive-only shell. That means
`~/.zprofile` will run on Mac before `~/.zshrc`. If the current setup puts
PATH mutations only in `.zshrc`, they'll still work (PATH is exported by
`.zshrc` too), but any assumption that "login-only files never run" would
break. Nothing in the current inventory relies on that, so it's a caution,
not a blocker.

### PATH order

The Fedora `.zshrc` prepends `~/.elan/bin` and `~/.local/bin` to PATH. On
Apple Silicon, Homebrew injects `/opt/homebrew/bin` and `/opt/homebrew/sbin`
into PATH via `eval "$(/opt/homebrew/bin/brew shellenv)"` (usually placed in
`~/.zprofile` by the Homebrew installer). Make sure `~/.local/bin` still wins
over `/opt/homebrew/bin` for tools you install manually there — otherwise a
`brew install mise` will shadow `~/.local/bin/mise` and cause confusion.

---

## What doesn't port

These are Section 13 items that have **no direct macOS equivalent** because
macOS's memory model is different. Nothing to install; just note the analog.

- **`earlyoom`** — no counterpart. macOS uses **jetsam**, an in-kernel
  priority-band-based termination mechanism (contrast: Linux OOM killer
  scores badness heuristics). Processes are killed from lowest priority band
  upward; SpringBoard/kernel are protected. jetsam is always on; you don't
  configure it. Some third-party tools (App Tamer, Endurance) surface
  memory-pressure knobs but none replicate earlyoom's userspace
  early-termination model, and none are needed — jetsam plus compressed
  memory plus dynamic swap generally handle overcommit without livelock.

- **16 GB btrfs swap on rotating file** — no counterpart needed. macOS uses
  **dynamic swap files** under `/private/var/vm/swapfile*`, grown on demand
  by the kernel. Filesystem is APFS (btrfs isn't available). Nothing to
  configure; nothing to size.

- **Tuned sysctls** (`vm.swappiness`, `vm.watermark_scale_factor`, etc.) —
  Linux-only knobs. macOS `sysctl` has a different namespace
  (`kern.maxvnodes`, `kern.maxfiles`, `vm.compressor_mode`, etc.) and Apple
  actively discourages tuning; changes revert on reboot unless persisted via
  `/etc/sysctl.conf` (which macOS does read, but Apple provides no formal
  contract on which keys are settable).

- **`sysrq=1`** — no counterpart. macOS has no Magic SysRq. Nearest analog is
  the power-button-based force-restart or the SMC reset for hard hangs.

- **`fc-cache`** — no counterpart needed. macOS's CoreText / ATS scans font
  directories on demand; there's no cache to refresh after dropping a font
  into `~/Library/Fonts/`. This is why the JetBrainsMono installer script
  should skip the `fc-cache -f` line on Mac.

- **Custom fonts installer script** — the Homebrew cask replaces
  `install-jetbrainsmono.sh` entirely on Mac; keep the script for Linux
  replicas.

---

## Custom-script GNU-vs-BSD audit

Both custom scripts (`slack-mcp-launcher`, `install-jetbrainsmono.sh`) are
bash and should port with minimal edits, but the following BSD-vs-GNU tool
differences must be checked line by line before running on Mac:

| GNU form (Linux) | BSD form (macOS) | Fix |
|------------------|------------------|-----|
| `readlink -f path` | not supported by BSD `readlink` | Use `readlink path` (single level) or install `brew install coreutils` and call `greadlink -f`. For scripts, `python3 -c 'import os,sys; print(os.path.realpath(sys.argv[1]))' "$path"` also works. |
| `sed -i 'expr' file` | requires backup suffix on BSD: `sed -i '' 'expr' file` | Use `sed -i.bak 'expr' file && rm file.bak` for portability, or install `brew install gnu-sed` and call `gsed`. |
| `grep -P` (PCRE) | not supported by BSD grep | Rewrite as `grep -E` (ERE), or install `brew install grep` and call `ggrep -P`. |
| `date -d '2 hours ago'` | not supported by BSD date | `date -v-2H` on macOS, or install `brew install coreutils` and call `gdate -d`. |
| `xargs -r` | `-r` is a GNU extension; BSD xargs already doesn't run on empty input | Drop `-r`; behavior matches by default. |
| `find -printf` | not supported by BSD find | Use `-exec printf '%s\n' {} \;` or install `brew install findutils` and call `gfind`. |
| `mktemp -d /tmp/foo.XXX` | template must not start with `/` on macOS in some paths; usually still works | Prefer `mktemp -d -t foo` for portability. |
| `stat -c '%s' file` | BSD stat uses `-f '%z' file` | Wrap: `if [[ "$OSTYPE" == darwin* ]]; then stat -f '%z' "$f"; else stat -c '%s' "$f"; fi`. |
| `sha256sum` | not present; use `shasum -a 256` | The Homebrew coreutils package provides `gsha256sum` too. |
| `readlink -f`, `fc-cache -f` (in the font installer) | see above; `fc-cache` doesn't exist on macOS | Guard the whole font-install step with `if [[ "$OSTYPE" != darwin* ]]; then …` and let Homebrew handle Mac. |

Recommendation: install `brew install coreutils findutils gnu-sed grep gawk`
early in the bootstrap, then either (a) prepend those tools' `gnubin`
directories to PATH — quick but breaks scripts that expect BSD behavior — or
(b) invoke the `g`-prefixed variants explicitly where portability matters.
Option (b) is safer for a mixed-fleet dotfiles repo.

---

## Suggested `bootstrap.sh` sketch

One-shot script for a fresh Mac. Assumes a clean install of macOS Sequoia or
Tahoe with only Safari open. Run in Terminal.app (before Ghostty exists).

### Phase 1: Homebrew + Brewfile

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Install Command Line Tools (needed by Homebrew)
xcode-select --install 2>/dev/null || true
# (Wait for the GUI dialog to finish before continuing.)

# 2. Install Homebrew
if ! command -v brew >/dev/null 2>&1; then
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
fi

# 3. Load brew into the current shell (Apple Silicon prefix)
eval "$(/opt/homebrew/bin/brew shellenv)"

# 4. Persist brew shellenv into ~/.zprofile
grep -q 'brew shellenv' "$HOME/.zprofile" 2>/dev/null || \
  echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> "$HOME/.zprofile"

# 5. Install everything from Brewfile
brew bundle --file="$HOME/dotfiles/Brewfile"
```

### Phase 2: `~/dotfiles/Brewfile`

```ruby
# Terminal emulator
cask "ghostty"

# Multiplexer
brew "zellij"

# Shell + prompt
brew "zsh"                 # optional; system zsh is fine
brew "starship"

# Runtime managers
brew "mise"

# Editor
brew "neovim"

# CLI utilities
brew "bat"
brew "eza"
brew "fd"                  # note: formula is "fd", not "fd-find"
brew "ripgrep"
brew "fzf"
brew "zoxide"
brew "tealdeer"
brew "jq"
brew "btop"

# Git
brew "git"
brew "gh"
brew "lazygit"

# Secrets
brew "pass"
brew "gnupg"
brew "pinentry-mac"        # native macOS pinentry dialog

# Update / dotfile management
brew "topgrade"
brew "stow"

# GNU userland (so custom scripts don't hit BSD-vs-GNU snags)
brew "coreutils"           # provides g-prefixed variants
brew "findutils"
brew "gnu-sed"
brew "grep"
brew "gawk"

# Font (nerd-fonts casks now live in the main homebrew/cask tap;
# no `tap "homebrew/cask-fonts"` needed since Homebrew 4.3.0, May 2024)
cask "font-jetbrains-mono-nerd-font"
```

### Phase 3: Follow-up commands

```bash
# 1. Install zinit (upstream one-liner — keeps .zshrc byte-identical to Linux)
if [[ ! -d "$HOME/.local/share/zinit/zinit.git" ]]; then
  bash -c "$(curl -fsSL https://raw.githubusercontent.com/zdharma-continuum/zinit/HEAD/scripts/install.sh)"
fi

# 2. Install elan (Lean 4 toolchain manager — no Homebrew formula)
if ! command -v elan >/dev/null 2>&1; then
  curl -sSf https://elan.lean-lang.org/elan-init.sh | sh -s -- -y --default-toolchain stable
fi

# 3. Install Claude Code CLI (official installer)
if ! command -v claude >/dev/null 2>&1; then
  curl -fsSL https://claude.ai/install.sh | bash
fi

# 4. Install Real-ESRGAN (no Homebrew formula; grab arm64 build)
if [[ ! -x "$HOME/.local/bin/realesrgan-ncnn-vulkan" ]]; then
  mkdir -p "$HOME/.local/bin"
  # (Fetch latest macOS build from xinntao/Real-ESRGAN-ncnn-vulkan releases,
  #  extract, chmod +x, and clear Gatekeeper quarantine.)
  # Example:
  # curl -L -o /tmp/resr.zip https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan/releases/download/vX.Y/realesrgan-ncnn-vulkan-vX.Y-macos.zip
  # unzip /tmp/resr.zip -d /tmp/resr/
  # mv /tmp/resr/realesrgan-ncnn-vulkan "$HOME/.local/bin/"
  # xattr -d com.apple.quarantine "$HOME/.local/bin/realesrgan-ncnn-vulkan"
  echo "Fetch realesrgan-ncnn-vulkan macOS build manually."
fi

# 5. Copy slack-mcp-launcher from the dotfiles repo (bash script)
cp "$HOME/dotfiles/bin/slack-mcp-launcher" "$HOME/.local/bin/slack-mcp-launcher"
chmod +x "$HOME/.local/bin/slack-mcp-launcher"

# 6. Stow the dotfiles packages that already work on macOS
cd "$HOME/dotfiles"
stow zsh ghostty zellij starship nvim claude mise

# 7. Configure GPG agent to use pinentry-mac
mkdir -p "$HOME/.gnupg"
grep -q 'pinentry-mac' "$HOME/.gnupg/gpg-agent.conf" 2>/dev/null || \
  echo "pinentry-program $(brew --prefix)/bin/pinentry-mac" >> "$HOME/.gnupg/gpg-agent.conf"
chmod 700 "$HOME/.gnupg"

# 8. Import GPG key (interactive)
echo "Import your GPG private key with: gpg --import /path/to/key.asc"
echo "Then trust it: gpg --edit-key buenrostrozd@outlook.com trust  # 5 = ultimate"

# 9. Clone password-store
if [[ ! -d "$HOME/.password-store" ]]; then
  git clone git@github.com:dangoodface/password-store.git "$HOME/.password-store"
fi

# 10. Seed tealdeer cache
tldr --update

# 11. Set up mise runtimes
mise use -g node@lts python@3.13 rust@stable

# 12. Change default shell to Homebrew zsh if desired
if [[ "$SHELL" != *"/opt/homebrew/bin/zsh" ]] && command -v /opt/homebrew/bin/zsh >/dev/null; then
  grep -q '/opt/homebrew/bin/zsh' /etc/shells || \
    echo "/opt/homebrew/bin/zsh" | sudo tee -a /etc/shells
  chsh -s /opt/homebrew/bin/zsh
fi

# 13. Open Ghostty settings once (triggers first-launch Gatekeeper approval)
open -a Ghostty || true

echo "Bootstrap complete. Restart Ghostty to pick up .zshrc + zinit."
```

### What's intentionally NOT in the bootstrap

- **earlyoom + swap + sysctls + sysrq** — no macOS equivalent needed (see
  "What doesn't port").
- **The Linux-only fonts installer** — Homebrew cask handles it on Mac.
- **`~/.gitconfig`** — per-machine per the current dotfiles README; user
  should set it manually (`git config --global user.name`, `user.email`,
  `user.signingkey`).
- **`~/.claude.json`, credentials, sessions, cache** — auth-bearing runtime
  state, not stowed by design.

---

## Cross-check against the source inventory

Every tool named in `terminal-setup-inventory.md` has a row in the table above:

- Section 1 (Ghostty) → row 1
- Section 2 (Zellij) → row 2
- Section 3 (Zsh, zinit, 4 plugins) → rows 3–8
- Section 4 (Starship) → row 9
- Section 5 (mise, elan) → rows 10–11
- Section 6 (Neovim/LazyVim) → row 12
- Section 7 (bat, eza, fd, ripgrep, fzf, zoxide, tealdeer, jq, btop) → rows 13–21
- Section 8 (git, gh, lazygit) → rows 22–24
- Section 9 (pass, gpg) → rows 25–26
- Section 10 (topgrade, stow) → rows 27–28
- Section 11 (realesrgan-ncnn-vulkan, slack-mcp-launcher, claude) → rows 29–31
- Section 12 (JetBrainsMono Nerd Font) → row 32
- Section 13 (earlyoom + swap + sysctls + sysrq) → row 33 (pointer to
  "What doesn't port")

No silent omissions.
