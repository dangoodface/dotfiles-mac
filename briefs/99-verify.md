# Brief 99 — Verify

**Goal**: prove the Mac feels like Daniel's Linux box.

Run every check below. Any failure means back up and fix the corresponding brief.

## Environment

```bash
sw_vers                                       # Sequoia 15 or Tahoe 16
uname -m                                      # arm64
brew --prefix                                 # /opt/homebrew
xcode-select -p                               # /Library/Developer/CommandLineTools
```

## Package layer

```bash
for t in ghostty zellij starship mise nvim bat eza fd rg fzf zoxide tldr jq btop \
         git gh lazygit pass gpg pinentry-mac topgrade stow greadlink gsed ggrep \
         elan claude; do
  command -v "$t" >/dev/null 2>&1 && printf "OK  %s\n" "$t" || printf "MISS %s\n" "$t"
done
# Expect zero MISS lines.

# Cask installs:
brew list --cask | grep -E 'ghostty|font-jetbrains-mono-nerd-font'
# Expect both.
```

## Shell + prompt

```bash
echo "$SHELL"                                 # /bin/zsh or /opt/homebrew/bin/zsh
zsh --version                                 # zsh 5.9 or newer
starship --version                            # 1.25.0 or newer

# Prompt smoke test: open Ghostty, look for:
# - No missing-glyph boxes anywhere
# - Tokyo Night powerline segments render
# - Directory + git branch + runtime versions show
```

## Configs stowed / present

```bash
for f in ~/.zshrc \
         ~/.config/ghostty/config \
         ~/.config/zellij/config.kdl \
         ~/.config/starship.toml \
         ~/.config/mise/config.toml \
         ~/.config/nvim/init.lua \
         ~/.claude/settings.json \
         ~/.config/btop/btop.conf; do
  [[ -e "$f" ]] && printf "OK  %s\n" "$f" || printf "MISS %s\n" "$f"
done
```

## zinit + plugins

```bash
[[ -d "$HOME/.local/share/zinit/zinit.git" ]] && echo "OK  zinit installed"
# In a new shell:
zsh -ic 'zinit list' 2>&1 | grep -qE 'zsh-completions.*zsh-autosuggestions.*zsh-syntax-highlighting|fzf-tab' && echo "OK  plugins loaded"
```

## Runtimes

```bash
mise ls | grep -E 'node.*24|python.*3.13|rust.*stable'  # all three present
node -v                                        # v24.x
python3 --version                              # 3.13.x
rustc --version                                # 1.x stable
elan --version                                 # elan 3.x or newer
lean --version                                 # 4.x
```

## Editor

```bash
nvim --version | head -1                       # NVIM v0.10+
nvim +checkhealth +qa 2>&1 | grep -Ei 'error|failed' | grep -v treesitter
# Expect no lines (treesitter build warnings on first run are fine).
```

## Terminal + multiplexer

Open Ghostty. Manual checks:

- `echo -e '  '` — three Nerd Font icons render, not boxes.
- Theme is Catppuccin Mocha (dark, warm undertone).
- Cmd+Shift+, opens the config reload / edit dialog.

```bash
zellij --version                               # 0.44.1 or newer
zellij setup --check                           # health check reports no problems
```

Enter zellij (`zellij attach --create test`), verify Ctrl-g engages the leader, HJKL moves focus, Ctrl-g + d detaches.

## Secrets

```bash
gpg --list-secret-keys | grep -q buenrostrozd@outlook.com && echo "OK  GPG key imported"
grep -q pinentry-mac ~/.gnupg/gpg-agent.conf && echo "OK  pinentry-mac wired"
pass ls 2>&1 | head -1                         # lists categories, no decrypt error
```

Test the `.zshrc` helper:

```bash
zsh -ic 'secret TESTVAR api/brave-search; [[ -n "$TESTVAR" ]] && echo "OK  secret helper works"'
```

## Git

```bash
git config --global --get user.email           # buenrostrozd@outlook.com
gh auth status                                 # Logged in as dangoodface
```

## Claude Code

```bash
claude --version                               # 2.1.x or newer
jq -r '.model' ~/.claude/settings.json         # claude-opus-4-x
jq '.permissions.allow | length' ~/.claude/settings.json  # 30+
claude mcp list                                # shows registered MCPs (github, context7, slack if wired)
```

## Custom scripts

```bash
which slack-mcp-launcher                       # if brief 08 done
which realesrgan-ncnn-vulkan                   # if brief 08 done
```

## Behavioral smoke test

Open a fresh Ghostty. Run each and confirm no errors:

```bash
ls        # eza with icons and git status
ll        # eza -la
lg        # lazygit TUI
cd -      # zoxide
cat ~/.zshrc | head -5   # bat with syntax
tldr git  # tealdeer output
btop      # btop TUI (Ctrl-C to exit)
top       # aliased to btop — same
```

## Done criteria

All of the above pass. No MISS. No red banner in `:checkhealth`. Prompt renders with no missing glyphs. `claude` launches into fullscreen TUI without permission-prompt spam for allowlisted commands.

Then STOP and ask Daniel to try the shell for 24 hours. Don't declare "done" from the automated checks alone — the muscle-memory test only passes when Daniel uses it.

## Cross-reference

- MAPPING.md — every tool
- TARGET.md "Verification: the 'feels like Daniel's Linux box' test"
