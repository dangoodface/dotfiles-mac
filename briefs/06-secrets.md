# Brief 06 — Secrets (pass + GPG + pinentry-mac)

**Goal**: replicate the Linux `pass`+GPG flow so the `secret NAME api/path` helper from `.zshrc` works and `pass ls` decrypts against Daniel's key.

`pass`, `gnupg`, and `pinentry-mac` were installed in brief 01.

## Steps

### 1. Import Daniel's GPG private key

**Interactive step — stop and ask Daniel** unless he's given you a `key.asc` file.

The key must be transferred out-of-band from the Linux box:

```bash
# ON THE LINUX BOX (Fedora — reference only, don't run this on Mac):
gpg --export-secret-keys --armor "buenrostrozd@outlook.com" > key.asc
# Transfer key.asc securely — USB, encrypted upload, etc.
```

On the Mac:

```bash
gpg --import /path/to/key.asc
gpg --edit-key buenrostrozd@outlook.com
> trust
> 5             # ultimate trust
> y
> quit
```

### 2. Configure pinentry-mac for native GPG dialogs

Without this, GPG uses `pinentry-tty` which is a broken UX in Ghostty.

```bash
mkdir -p ~/.gnupg
chmod 700 ~/.gnupg

# Point gpg-agent at pinentry-mac
grep -q 'pinentry-mac' ~/.gnupg/gpg-agent.conf 2>/dev/null || \
  echo "pinentry-program $(brew --prefix)/bin/pinentry-mac" >> ~/.gnupg/gpg-agent.conf

# Restart the agent so it picks up the change
gpgconf --kill gpg-agent
```

### 3. Clone the password-store

`~/.password-store/` is Daniel's private repo — separate from dotfiles.

```bash
if [[ ! -d "$HOME/.password-store" ]]; then
  git clone git@github.com:dangoodface/password-store.git "$HOME/.password-store"
fi
```

If the target machine hasn't uploaded an SSH key to GitHub yet, use HTTPS with `gh auth login` first (see brief 07 sequencing — reorder if needed).

### 4. Test decryption

```bash
pass ls                    # should list categories; may pop pinentry-mac dialog
pass show api/brave-search # test decrypt of one entry; enters passphrase via pinentry-mac
```

If pinentry-mac doesn't appear and pass hangs, `gpg-agent.conf` isn't being read — try `gpgconf --kill gpg-agent` again and re-test.

## Gotchas

- **`pinentry-mac` path**: `$(brew --prefix)/bin/pinentry-mac` is
  `/opt/homebrew/bin/pinentry-mac` on Apple Silicon. Hardcoding is fine here
  since this is a Mac-only brief.
- **Clipboard**: `pass -c <entry>` copies to the macOS clipboard via `pbcopy`
  — pass detects the platform, no config needed.
- **SSH key for password-store repo**: if `git clone git@github.com:...`
  fails with auth error, either (a) `gh auth login` and use HTTPS, or (b)
  generate an SSH key and add to GitHub. Prefer (a) — one less credential to
  manage.
- **Do NOT commit `~/.gnupg/`** to any dotfiles repo. Private keys stay
  in encrypted offline storage per the Linux dotfiles README.

## Verify

```bash
gpg --list-secret-keys buenrostrozd@outlook.com   # shows the imported key
cat ~/.gnupg/gpg-agent.conf                       # contains pinentry-program line
pass ls                                            # decrypts, lists entries

# The `secret` helper from .zshrc:
secret TEST_VAR api/brave-search                   # sets $TEST_VAR without leaking to history
[[ -n "$TEST_VAR" ]] && echo "OK — secret helper works"
```

## Cross-reference

- MAPPING.md rows 25–26 (pass + gnupg)
- INVENTORY.md §9
- Linux dotfiles README "Per-machine setup" section — original GPG import steps
