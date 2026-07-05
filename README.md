# dotfiles-mac

A specification repo for replicating Daniel Buenrostro's Fedora 44 dev environment on **Apple Silicon macOS** (Sequoia 15 / Tahoe 16).

The repo is itself the instruction set — another Claude Code session reads the briefs in `briefs/`, uses the configs in `reference-configs/`, and implements the setup on a target Mac. Briefs are goal-and-constraint, not step-by-step — the implementing Claude is expected to make judgment calls (choose between equivalent tools, adapt to macOS version differences, deal with Gatekeeper prompts) and verify the result.

## Who this is for

A future Claude Code session running on a fresh Mac, tasked with bootstrapping the same dev environment Daniel has on Fedora 44. The implementing session should:

1. Read `TARGET.md` for the high-level goal and design constraints.
2. Read `MAPPING.md` for the exhaustive tool-by-tool Fedora → macOS mapping (install commands, config paths, gotchas).
3. Read `INVENTORY.md` for the Fedora source-of-truth snapshot (what's actually running on Daniel's Linux box today).
4. Work through `briefs/` in numerical order — each is a single-phase goal with verification.
5. Use `reference-configs/` for verbatim cross-platform configs (nvim, starship, claude settings, zellij) — no porting needed, just drop them in.
6. Cross-reference Daniel's Linux dotfiles at <https://github.com/dangoodface/dotfiles> when intent is unclear.
7. Verify with `briefs/99-verify.md` before declaring done.

## Repo structure

```
dotfiles-mac/
├── README.md                    # this file
├── TARGET.md                    # what we're building, in plain language
├── MAPPING.md                   # exhaustive Fedora → macOS tool mapping (~30 rows)
├── INVENTORY.md                 # Fedora source-of-truth snapshot (2026-07-05)
├── briefs/                      # implementation briefs, ordered
│   ├── 00-prerequisites.md
│   ├── 01-brewfile.md
│   ├── 02-shell-and-prompt.md
│   ├── 03-runtimes.md
│   ├── 04-terminal-and-multiplexer.md
│   ├── 05-editor.md
│   ├── 06-secrets.md
│   ├── 07-claude-code.md
│   ├── 08-extras.md
│   └── 99-verify.md
└── reference-configs/           # cross-platform configs, copy verbatim
    ├── zsh/zshrc
    ├── ghostty/config
    ├── zellij/config.kdl + layouts/
    ├── starship/starship.toml
    ├── mise/config.toml
    ├── claude/settings.json
    ├── nvim/                    # entire LazyVim tree
    └── btop/btop.conf
```

## What this repo deliberately does NOT contain

- **An "install everything" mega-script.** Briefs are separable so the implementing Claude can skip components, swap equivalents, or stop and ask Daniel mid-bootstrap.
- **Secrets or per-machine state.** Same exclusion list as the Linux dotfiles: GPG private keys, password store, OAuth tokens, machine-local git identity, `~/.claude.json` OAuth. Import those manually per `briefs/06-secrets.md`.
- **P0 hardening (earlyoom/sysctls/sysrq).** macOS uses jetsam + compressed memory + dynamic swap; nothing to install or tune — see MAPPING.md §"What doesn't port".
- **Any Linux-only tooling.** No `fc-cache`, no `xclip`, no `systemd`, no rpm-fusion, no dnf assumptions.

## Source of truth

The Linux dotfiles at <https://github.com/dangoodface/dotfiles> are the design reference. When this repo and the Linux repo disagree, the Linux repo is intent — this repo is the macOS translation. Configs in `reference-configs/` are byte-identical copies of the Linux stowed files; if they drift, the Linux repo wins.

## Design decisions worth flagging up front

- **Package manager**: **Homebrew** on Apple Silicon (prefix `/opt/homebrew`). No MacPorts, no Nix (out of scope).
- **Shell**: system zsh 5.9 is fine — no need to install Homebrew's zsh unless the user wants faster updates.
- **zinit**: install via the upstream one-liner (not `brew install zinit`) so `.zshrc` stays byte-identical to the Linux version.
- **GPG pinentry**: use `pinentry-mac` for a native password dialog (Homebrew formula).
- **Fonts**: use the Homebrew cask `font-jetbrains-mono-nerd-font`, NOT the Linux `install-jetbrainsmono.sh` script (which writes to the wrong path on Mac and runs a nonexistent `fc-cache`).
