# Brief 07 — Claude Code CLI + settings

**Goal**: install Claude Code and drop in the same `settings.json` as Linux (permissions allowlist + plugins).

## Steps

### 1. Install Claude Code

Anthropic's official installer:

```bash
if ! command -v claude >/dev/null 2>&1; then
  curl -fsSL https://claude.ai/install.sh | bash
fi
```

Same install layout as Linux: `~/.local/bin/claude` symlink → `~/.local/share/claude/versions/<version>/`.

Ensure `~/.local/bin` is on PATH — the Linux `.zshrc` prepends it via `path=("$HOME/.local/bin" …)`, so once brief 02 has stowed the zshrc, PATH is set.

### 2. Stow or copy the settings file

```bash
# Preferred (Linux dotfiles cloned):
cd ~/dotfiles && stow claude

# Or verbatim:
mkdir -p ~/.claude
cp ~/dotfiles-mac/reference-configs/claude/settings.json ~/.claude/settings.json
```

### 3. First-run auth (interactive)

```bash
claude
```

Claude Code prompts for API key or OAuth on first launch. Daniel has a Claude Max subscription — use the OAuth flow.

Auth-bearing files land at:
- `~/.claude.json` (OAuth tokens — DO NOT commit)
- `~/.claude/credentials.json` (mode 600)
- `~/.claude/sessions/` (runtime state)
- `~/.claude/cache/`

All excluded from the dotfiles by design.

### 4. MCP server re-registration (interactive, deferred)

The Linux box has MCP servers registered via `claude mcp add …`. These are per-machine — re-register on Mac after brief 07 completes:

```bash
# GitHub MCP (needs gh auth first — see brief 08)
gh auth refresh
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer $(gh auth token)"

# Context7 MCP
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```

Slack MCP requires `slack-mcp-launcher` — see brief 08.

## Gotchas

- The settings.json includes `"enabledPlugins": { "frontend-design@claude-plugins-official": true }`. That plugin auto-installs on first `claude` run; no manual step needed.
- `settings.json` field `"tui": "fullscreen"` — works on macOS Ghostty identically.
- The `"model": "claude-opus-4-7"` field pins the model. If Anthropic renames or deprecates this ID before the Mac bootstrap, either bump to `claude-opus-4-8` (the latest at the time of writing) or remove the field to use the default.

## Verify

```bash
claude --version           # 2.1.x or newer
ls -la ~/.local/bin/claude # symlink into versions dir
cat ~/.claude/settings.json | jq '.permissions.allow | length'   # should be 30+
```

Then launch `claude` interactively, confirm it opens with the fullscreen TUI and no permission-prompt spam for the allowlisted commands.

## Cross-reference

- MAPPING.md row 31
- INVENTORY.md §11 (claude subsection)
- reference-configs/claude/settings.json — the target file
