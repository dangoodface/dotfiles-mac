# Brief 03 — Runtime version managers (mise + elan)

**Goal**: install `mise` (already covered by brief 01's Brewfile) with the Linux `config.toml`, and install `elan` for the Lean 4 toolchain (no Homebrew formula).

## Steps

### 1. mise config

If you stowed the Linux dotfiles in brief 02, `mise/config.toml` is already
stowed. Otherwise:

```bash
mkdir -p ~/.config/mise
cp ~/dotfiles-mac/reference-configs/mise/config.toml ~/.config/mise/config.toml
```

Then activate the runtimes:

```bash
mise install                     # reads ~/.config/mise/config.toml, installs node/python/rust
mise use -g node@lts python@3.13 rust@stable
```

### 2. elan (Lean 4 toolchain manager)

No Homebrew formula. Use the official installer:

```bash
if ! command -v elan >/dev/null 2>&1; then
  curl -sSf https://elan.lean-lang.org/elan-init.sh | sh -s -- -y --default-toolchain stable
fi
```

The installer drops binaries under `~/.elan/bin/` (lake, lean, leanc, leanchecker, leanmake, leanpkg). The Linux `.zshrc` already prepends `~/.elan/bin` to PATH, so nothing extra is needed once elan is installed.

## Gotchas

- On Apple Silicon, mise pulls arm64 runtimes by default. If a specific project needs an x86_64 tool (rare), set `arch: x86_64` per-tool in that project's `mise.toml`. Do NOT flip global arch — Rosetta is not the default.
- Lean 4 has native arm64 releases as of late 2024; elan pulls the right one automatically. The first `elan default stable` will download several hundred MB — expect a slow first run.
- If mise's `activate zsh` line in `.zshrc` complains that mise isn't on PATH, ensure `/opt/homebrew/bin` is loaded via `brew shellenv` in `~/.zprofile` (brief 00 step 4).

## Verify

```bash
mise --version
mise ls           # should show node LTS, python 3.13, rust stable
elan --version
lean --version    # after `elan default stable` finishes
```

## Cross-reference

- MAPPING.md rows 10–11
- INVENTORY.md §5 — the source runtime versions
