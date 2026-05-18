# GitHub Sync Stability Plan

Created: 2026-05-18
Owner: Eric + Codex
Status: Proposed

## Goal

Make local Git, Codex shell, GitHub CLI, and GitHub remote synchronization reliable enough for routine push, pull, PR, and review workflows.

## Diagnosis

Current blockers:

- `/Users/ericxin/.zshrc` hard-codes:
  - `HTTP_PROXY=http://127.0.0.1:7897`
  - `HTTPS_PROXY=http://127.0.0.1:7897`
- The current shell cannot reach `127.0.0.1:7897`.
- Removing proxy variables causes GitHub DNS resolution to fail.
- A Clash Verge process is listening on `127.0.0.1:33331`, but relying on a changing local port is fragile.
- GitHub CLI authentication completed in browser, but token verification failed while the shell network path was broken.

This is primarily a network/proxy stability issue, not a Git repository issue.

## Stable Target State

1. No stale hard-coded proxy is auto-exported from shell startup files.
2. The proxy client exposes a fixed, verified HTTP(S) proxy port.
3. GitHub access works from a normal terminal and from Codex shell.
4. Git authentication uses either SSH keychain or GitHub CLI, with SSH preferred for long-term stability.
5. This repo can run:
   - `git fetch origin`
   - `git push -u origin main`
   - `git pull --ff-only`

## Recommended Fix

Use SSH for GitHub authentication and a fixed proxy/network path for GitHub traffic.

### Step 1 - Stop Auto-Exporting a Dead Proxy

Replace the hard-coded proxy lines in `/Users/ericxin/.zshrc` with explicit helper functions:

```zsh
export NO_PROXY="localhost,127.0.0.1,::1,*.local"

proxy_on() {
  export HTTP_PROXY="http://127.0.0.1:7897"
  export HTTPS_PROXY="http://127.0.0.1:7897"
  export ALL_PROXY="socks5://127.0.0.1:7897"
}

proxy_off() {
  unset HTTP_PROXY HTTPS_PROXY ALL_PROXY http_proxy https_proxy all_proxy
}
```

Do not enable `proxy_on` automatically unless `7897` is confirmed stable.

### Step 2 - Make Clash Verge Port Stable

In Clash Verge, set a fixed mixed HTTP/SOCKS port, preferably:

```text
127.0.0.1:7897
```

Then verify from a normal terminal:

```bash
lsof -nP -iTCP:7897 -sTCP:LISTEN
curl -x http://127.0.0.1:7897 -I https://github.com
```

If this fails, fix Clash Verge before touching Git again.

### Step 3 - Use SSH for GitHub

Create a GitHub SSH key if needed:

```bash
ssh-keygen -t ed25519 -C "xinhao.xjtu@foxmail.com" -f ~/.ssh/id_ed25519_github
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_github
pbcopy < ~/.ssh/id_ed25519_github.pub
```

Add the copied public key to GitHub:

```text
GitHub -> Settings -> SSH and GPG keys -> New SSH key
```

Add SSH config:

```sshconfig
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github
  AddKeysToAgent yes
  UseKeychain yes
```

Verify:

```bash
ssh -T git@github.com
```

### Step 4 - Switch This Repo Remote to SSH

```bash
cd /Users/ericxin/Documents/Codex/codex-capability-building
git remote set-url origin git@github.com:simhell1210/Codex.git
git fetch origin
git push -u origin main
```

### Step 5 - Verify Inside Codex

After restarting Codex, verify:

```bash
env | grep -i proxy
git fetch origin
git status --short --branch
```

Codex is ready for GitHub sync when both `git fetch origin` and `git push` work from inside this workspace.

## Permission Notes

Codex cannot be made completely unrestricted. The app intentionally sandboxes:

- `.git` metadata writes.
- Network access.
- Files outside the workspace.
- Credentials and keychain files.

The practical goal is not zero prompts forever. The goal is:

- Persistent workspace permission for this project.
- Stable GitHub network path.
- Stable GitHub authentication.
- Minimal repeated approvals during normal work.

## Verification Record

The capability is complete only after a successful push from this repo to `simhell1210/Codex`.
