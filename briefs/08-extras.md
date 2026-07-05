# Brief 08 — Extras (git identity, gh auth, realesrgan, slack-mcp-launcher, btop config)

**Goal**: install the last handful of items that don't fit brew bundle or the stow pattern.

## Steps

### 1. Git identity (per-machine)

```bash
git config --global user.name  "Daniel Buenrostro"
git config --global user.email "buenrostrozd@outlook.com"
git config --global init.defaultBranch main

# GPG signing (optional but matches the Linux setup)
GPG_KEY=$(gpg --list-secret-keys --keyid-format=long buenrostrozd@outlook.com \
  | awk '/^sec/ {split($2, a, "/"); print a[2]; exit}')
git config --global user.signingkey "$GPG_KEY"
git config --global commit.gpgsign true
```

### 2. gh auth

```bash
gh auth login
# Choose: GitHub.com → HTTPS → Y (auth git with gh credentials) → Login with browser
```

### 3. realesrgan-ncnn-vulkan (no Homebrew formula)

Direct download from upstream releases:

```bash
mkdir -p ~/.local/bin
# Find the latest macOS build:
LATEST=$(gh release list --repo xinntao/Real-ESRGAN --limit 1 --json tagName -q '.[0].tagName')
# xinntao releases ship a macos build under the Real-ESRGAN repo. Verify the asset name
# on the release page (has drifted historically — sometimes "macos", sometimes "osx", sometimes
# absent entirely and you need the ncnn-vulkan subrepo).
# Sketch (verify URL before running):
#   curl -L -o /tmp/resr.zip https://github.com/xinntao/Real-ESRGAN/releases/download/$LATEST/realesrgan-ncnn-vulkan-macos.zip
#   unzip /tmp/resr.zip -d /tmp/resr
#   mv /tmp/resr/realesrgan-ncnn-vulkan ~/.local/bin/
#   chmod +x ~/.local/bin/realesrgan-ncnn-vulkan
# Clear Gatekeeper quarantine so it runs without user approval each launch:
#   xattr -d com.apple.quarantine ~/.local/bin/realesrgan-ncnn-vulkan
echo "Fetch the arm64 macOS build of realesrgan-ncnn-vulkan manually — verify the asset URL on the release page first."
```

**Do not automate blindly** — the upstream release naming has drifted. Verify the current asset URL on the GitHub release page and adapt.

### 4. slack-mcp-launcher (custom bash script)

```bash
if [[ -f ~/dotfiles-mac/reference-configs/bin/slack-mcp-launcher ]]; then
  cp ~/dotfiles-mac/reference-configs/bin/slack-mcp-launcher ~/.local/bin/slack-mcp-launcher
  chmod +x ~/.local/bin/slack-mcp-launcher
fi
```

**Audit before running** — the script is bash and may use GNU-only tool forms. Grep for:

```bash
grep -nE 'readlink -f|sed -i [^'"'"']|grep -P|xargs -r|find -printf|stat -c|sha256sum' \
  ~/.local/bin/slack-mcp-launcher
```

Any hit needs the fix from MAPPING.md "Custom-script GNU-vs-BSD audit" table.

Then register the Slack MCP with Claude Code:

```bash
claude mcp add slack ~/.local/bin/slack-mcp-launcher
```

The launcher reads `xoxc`/`xoxd` from `pass` — brief 06 must be done first.

### 5. btop config port

The Linux btop config (`~/.config/btop/btop.conf`) is 10 KB of customization. Most settings port cleanly; a few reference Linux-only devices.

```bash
mkdir -p ~/.config/btop
cp ~/dotfiles-mac/reference-configs/btop/btop.conf ~/.config/btop/btop.conf
```

Launch `btop`, then check for red error banners in the log. Likely tweaks:
- Disk auto-detect will re-scan APFS volumes (no config needed).
- GPU stats may be blank — Apple Silicon exposes GPU via a different interface than Linux DRM.
- Per-process file-descriptor counts require elevated privileges — skip.

### 6. topgrade + tealdeer cache seed

```bash
tldr --update           # seed the tealdeer cache — first run does this too
topgrade --version      # sanity check
```

## Gotchas

- If `gh auth login` fails on the browser step (rare in headless environments — not applicable on a Mac laptop), fall back to `gh auth login --with-token < token.txt`.
- realesrgan on Apple Silicon runs via **MoltenVK** (Vulkan → Metal shim). Upstream bundles what it needs; no separate MoltenVK install required.
- If the slack-mcp-launcher script needs a slack-mcp binary that's Linux-only, check the korotovsky repo for a macOS release or a `go install` route.

## Verify

```bash
git config --global --get user.email  # buenrostrozd@outlook.com
gh auth status                        # Logged in to github.com as dangoodface
which realesrgan-ncnn-vulkan          # ~/.local/bin/realesrgan-ncnn-vulkan (if installed)
which slack-mcp-launcher              # ~/.local/bin/slack-mcp-launcher (if installed)
btop --version                        # 1.x — launches without red errors
claude mcp list                       # shows registered MCPs
```

## Cross-reference

- MAPPING.md rows 22 (git), 23 (gh), 29 (realesrgan), 30 (slack-mcp-launcher), 21 (btop)
- INVENTORY.md §7 (btop), §8 (git+gh), §11 (extras)
