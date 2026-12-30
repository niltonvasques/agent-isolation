# Isolating AI coding agents on Linux

Run AI coding agents (Claude Code, Codex and similar) as a dedicated Linux user, `agent`, so they can't read your SSH/GPG keys, password vault, browser cookies, tokens or anything else in your home. They only see what you share with them in `/srv/work`.

```
users
├── you                  keys, vault, gpg-agent, ssh-agent, browser
│   └── ~  (700)         agent can't even list it
│
└── agent                runs Claude Code / Codex
    ├── no password, no sudo, not in wheel/sudo/docker/libvirt
    ├── own Claude and Codex logins
    └── /srv/work/       (group agentwork, setgid 2770 + default ACLs)
        └── projects shared with the agent
```

**Before you start**
- You need a Linux machine with `sudo` and the `acl` package (`setfacl`).
- Run every command as your normal user, not from a root shell: `$USER` and `$HOME` must be yours.
- Names are examples: `agent` (user), `agentwork` (group), `/srv/work` (shared folder). If you change them, change them everywhere.
- Steps 1 to 5 are the core setup. The rest is optional.

## Why a separate user

- An agent running as your user can read everything you can: `~/.ssh`, `~/.gnupg`, `~/.password-store`, browser cookies, CLI tokens (`~/.config/gh`, cloud credentials), `.env` files, shell history.
- Moving only the keys elsewhere protects only what you remember to move.
- A separate user blocks your home by default: the agent sees only what you share.

### What this doesn't protect

- **Anything you share.** The agent can read, change or delete everything in `/srv/work`. Keep backups.
- **The network.** The agent has internet access and can reach services on `localhost`, such as a database without a password.
- **Files readable by everyone** outside your home, such as network shares or disks mounted with open permissions.
- **Code the agent wrote that you run as yourself.** Scripts, builds, tests and Git hooks from `/srv/work` run with your permissions. See [step 5](#5-review-and-sign-commits-as-yourself).

## 1. Lock down your home

```bash
# Only you can enter, list or read your home.
chmod 700 ~

# Keys: folders 700, files 600.
for d in ~/.ssh ~/.gnupg; do
  [ -d "$d" ] || continue
  find "$d" -type d -exec chmod 700 {} +
  find "$d" -type f -exec chmod 600 {} +
done
```

Do the same for any other folder where you keep keys or backups of them. If a service such as a web server reads files from your home, it loses access: move those files elsewhere.

## 2. Create the agent user and the shared workspace

```bash
# User "agent" with its own home (-m) and bash as its shell (-s).
sudo useradd -m -s /bin/bash agent

# Lock its password, so nobody can log in with one.
sudo passwd -l agent

# Group for shared folders, with both users in it.
sudo groupadd agentwork
sudo usermod -aG agentwork "$USER"
sudo usermod -aG agentwork agent

# Shared workspace. 2770 = full access for you and the group, nothing for others;
# the 2 (setgid) makes new files inherit the agentwork group.
sudo install -d -o "$USER" -g agentwork -m 2770 /srv/work

# Group read/write on everything inside, now and for files created later (d:).
sudo setfacl -R -m g:agentwork:rwX -m d:g:agentwork:rwX /srv/work

# Let the agent's Git work in repos that you own.
sudo -iu agent git config --global --add safe.directory '/srv/work/*'
```

**Log out and back in** so your session joins the new group. Until then, writing to the agent's files fails with `Permission denied`.

**Check it:**

```bash
sudo -u agent ls "$HOME"              # must fail: Permission denied
sudo -u agent ls "/run/user/$(id -u)" # must fail: your ssh-agent and gpg-agent sockets live here
id agent                              # only the groups agent and agentwork
sudo -l -U agent                      # "not allowed to run sudo"
sudo -iu agent sh -c 'echo "$SSH_AUTH_SOCK"'          # must be empty
sudo -u agent touch /srv/work/test && rm /srv/work/test  # must work
```

**Gotchas:**
- **Reused group ID.** The agent's new group may get the ID of a group deleted long ago that still owns old files. `sudo find / -xdev -gid "$(id -g agent)" -not -path '/home/agent/*'` should list nothing except, possibly, the agent's mail file.
- **Open mounts.** To keep the agent out of `/mnt`, for example: `sudo setfacl -m u:agent:--- /mnt`.

## 3. Share folders with the agent

`mv` keeps the old group and permissions, so the `/srv/work` defaults don't apply to moved folders. The `share-agent` script ([source](#share-agent)) handles it. Save it as `~/.local/bin/share-agent` and run `chmod +x` on it.

```bash
# Move a folder into /srv/work, leave a symlink at the old path, give the agent read/write.
share-agent ~/projects/some-folder

# Fix permissions of something already in /srv/work.
share-agent /srv/work/some-folder
```

For each path, it:
1. **Refuses key stores**, such as `~/.ssh` or `~/.config`, and any folder that contains one.
2. **Warns about secrets.** It looks for `.env`, `*.pem`, `*.key`, `id_*`, credentials, and remote URLs with an embedded password or token in `.git/config`, and asks before sharing. It matches file names, so it won't catch a secret inside source code or Git history.
3. **Moves the path and leaves a symlink** for you. The agent can't use the link, since it can't enter your home.
4. **Fixes access**: group, permissions, setgid and default ACLs.

**Careful:** `rm -rf ~/projects/some-folder/` with a trailing slash follows the link and deletes the real files in `/srv/work`.

## 4. Install and sign in as the agent

Tools installed inside your home are invisible to the agent, so it needs its own copies. Skip the install if they are system packages (`/usr/bin`).

```bash
# Open a shell as the agent.
sudo -iu agent

# Then, in that shell:
curl -fsSL https://claude.ai/install.sh | bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
exit
```

```bash
# Claude Code: run /login and open the printed URL in your own browser.
sudo -iu agent claude

# Codex: sign in with a device code.
sudo -iu agent codex login --device-auth
```

<details><summary>If the Codex login fails but you're signed in as your own user</summary>

Copy your login to the agent:

```bash
sudo install -d -o agent -g agent -m 700 /home/agent/.codex
sudo install -o agent -g agent -m 600 ~/.codex/auth.json /home/agent/.codex/auth.json
sudo -iu agent codex login status
```

Then stop using Codex from your own user: two users refreshing the same token can sign one of them out.

</details>

## 5. Review and sign commits as yourself

The agent can't use your keys, so it commits unsigned and you sign after reviewing. Never pass it your `SSH_AUTH_SOCK` or gpg-agent socket (no `ssh -A`, no shared sockets).

**Don't sign or push from inside `/srv/work`.** The agent can write to `.git/hooks` and `.git/config` there, and Git would run those commands as you. Keep your own clone outside `/srv/work` and fetch from the shared one:

```bash
cd ~/projects/my-clone
git fetch /srv/work/<project> <branch>
git log -p HEAD..FETCH_HEAD       # review
git merge -S --no-ff FETCH_HEAD   # signed merge commit
git push
```

If Git complains about `dubious ownership`, part of the shared repo is owned by the agent. Allow that one path with `git config --global --add safe.directory /srv/work/<project>/.git`.

The same applies to running the project: run builds and tests as `agent`, or review the code first.

## Daily use

```bash
sudo -iu agent              # or: machinectl shell agent@
cd /srv/work/<project>
claude                      # or: codex
```

## Optional: images for the agent

Pasting an image into an agent running as `agent` fails, because it has no access to your desktop session. That's on purpose. **Never give it `WAYLAND_DISPLAY`/`DISPLAY`, the display sockets or `xhost` access.** A program with display access can read the clipboard, including copied passwords. Pasting text still works, because your terminal types it into the agent.

Put images where the agent can read them instead:

- **Screenshots:** `mkdir -p /srv/work/screenshots`, save them there, and type the file's path in the prompt.
- **Clipboard:** save `clip-to-agent` ([source](#clip-to-agent)) as `~/.local/bin/clip-to-agent`, run `chmod +x` on it, and bind it to a key in your desktop, such as `Super + Alt + V`. Copy an image, press the key, then paste in the agent's terminal. The script saves the image to `/srv/work/clipboard` (keeping the 50 newest) and replaces the clipboard with its path.

The agent still never reads the clipboard: only images you push with the key reach it.

## Optional: block the agents for your own user

This keeps you from starting an agent as yourself out of habit. Do it last, once the agent user works.

```bash
# Remove your own logins (the agent has its own).
rm -f ~/.claude/.credentials.json ~/.codex/auth.json
```

- **Installed in your home:** uninstall them.
- **Installed as system packages:** deny your user access to the program files. Paths vary by distribution; these are Arch's:

```bash
sudo setfacl -R -m "u:$USER:---" /usr/bin/claude /usr/bin/codex /usr/lib/claude-code /usr/lib/openai-codex
claude --version   # should now fail with "Permission denied"
```

Package upgrades replace these files and drop the ACL, so re-apply it after each one.

<details><summary>Arch: re-apply automatically with a pacman hook</summary>

Save as `/etc/pacman.d/hooks/deny-agents.hook`, replacing `YOUR_USER`:

```ini
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = claude-code
Target = openai-codex

[Action]
Description = Blocking Claude Code and Codex for YOUR_USER (agents run as "agent")...
When = PostTransaction
Exec = /usr/bin/setfacl -R -m u:YOUR_USER:--- /usr/bin/claude /usr/bin/codex /usr/lib/claude-code /usr/lib/openai-codex
```

</details>

## Extra layers (not replacements)

- **Claude Code sandbox and `permissions.deny` rules.** Useful on top, but weaker alone, because the agent would still run as your user.
- **Hardware tokens (OpenPGP card, FIDO2 `ssh-sk`).** The private key can't be copied off the device.
- **A virtual machine.** Stronger isolation, since the agent doesn't share your kernel or `localhost`.

## Undo

```bash
# Move your projects out of /srv/work first. This deletes the agent's home and logins.
sudo userdel -r agent
sudo groupdel agentwork
```

## Scripts

### share-agent

To refuse more folders, list them separated by `:` in `SHARE_AGENT_REFUSE`.

<details><summary>~/.local/bin/share-agent</summary>

```bash
#!/bin/bash
# Share files or folders with the "agent" user through /srv/work.
#   share-agent ~/projects/foo      move it to /srv/work/foo, leave a symlink, grant access
#   share-agent /srv/work/foo       only fix permissions
set -euo pipefail

WORK=${SHARE_AGENT_WORK:-/srv/work}
GROUP=${SHARE_AGENT_GROUP:-agentwork}
ME=$(id -un)
# Extra folders to refuse, separated by ":".
IFS=: read -r -a REFUSE <<<"${SHARE_AGENT_REFUSE:-}"

die() { echo "share-agent: $*" >&2; exit 1; }

[ $# -gt 0 ] || die "usage: share-agent <path>..."
[ -d "$WORK" ] || die "$WORK does not exist (run the root setup first)"
id -Gn | tr ' ' '\n' | grep -qxF -- "$GROUP" ||
  die "this session is not in group $GROUP yet: log out and back in, or run 'newgrp $GROUP'"

# Prints anything that looks like a secret.
find_secrets() {
  find "$1" -name node_modules -prune -o \( -type f -o -type l \) \( \
    -name '.env' -o -name '.env.*' -o -name '*.pem' -o -name '*.key' -o -name '*.p12' -o -name '*.pfx' \
    -o -name '*.jks' -o -name '*.keystore' -o -name 'id_*' -o -iname '*credential*' -o -name '*.gpg' \
    -o -name '.netrc' -o -name '.npmrc' -o -name '.pgpass' -o -name 'master.key' \) -print
  # Remote URLs with an embedded password or token (prints the file, never the URL).
  find "$1" -name node_modules -prune -o -type f -path '*.git*/config' \
    -exec grep -lE 'https?://[^/@[:space:]]+@' {} + || true
}

fix_access() {
  # Only my own files: files the agent created already inherit the right ACL.
  find "$1" -user "$ME" ! -type l -exec chgrp "$GROUP" {} + -exec chmod g+rwX {} +
  find "$1" -user "$ME" -type d -exec chmod g+s {} + \
    -exec setfacl -m "g:$GROUP:rwX,d:g:$GROUP:rwX" {} +
  find "$1" -user "$ME" -type f -exec setfacl -m "g:$GROUP:rwX" {} +
}

for arg in "$@"; do
  arg=${arg%/}
  [ -n "$arg" ] && [ -e "$arg" ] || die "not found: ${arg:-/}"
  real=$(realpath -- "$arg")
  work=$(realpath -- "$WORK")

  [ "$real" != "$work" ] || die "give a path inside $WORK, not $WORK itself"
  inside=no; case "$real/" in "$work"/*) inside=yes ;; esac

  if [ "$inside" = no ]; then
    [ ! -L "$arg" ] || die "$arg is a symlink to $real: share the real path instead"
    [ "$(stat -c %U -- "$real")" = "$ME" ] || die "$real is not yours"
    # Refuse key stores and anything that contains them (including $HOME itself).
    for p in "$HOME/.ssh" "$HOME/.gnupg" "$HOME/.password-store" "$HOME/.config" "$HOME/.claude" \
             "$HOME/.codex" "$HOME/.local" "$HOME/.aws" "$HOME/.kube" "$HOME/.mozilla" "${REFUSE[@]}"; do
      [ -n "$p" ] || continue
      p=$(realpath -m -- "$p")
      case "$p/" in "$real"/*) die "refusing: $real contains or is $p" ;; esac
      case "$real/" in "$p"/*) die "refusing: $real is inside $p" ;; esac
    done
  fi

  secrets=$(find_secrets "$real")
  if [ -n "$secrets" ]; then
    echo "Possible secrets in $real:"
    head -n 30 <<<"$secrets" | sed 's/^/  /'
    n=$(wc -l <<<"$secrets"); [ "$n" -le 30 ] || echo "  ... and $((n - 30)) more"
    read -r -p "Share anyway? [y/N] " answer || answer=n
    [[ $answer == [yY] ]] || { echo "Skipped $arg"; continue; }
  fi

  target=$real
  if [ "$inside" = no ]; then
    target=$work/$(basename -- "$real")
    [ ! -e "$target" ] && [ ! -L "$target" ] || die "$target already exists"
    # /home and /srv can be different disks: then mv copies, so check space first.
    if [ "$(stat -c %d -- "$real")" != "$(stat -c %d -- "$work")" ]; then
      need=$(du -sk -- "$real" | cut -f1)
      free=$(df -Pk -- "$work" | awk 'NR==2 {print $4}')
      [ "$((need + 5242880))" -lt "$free" ] ||
        die "not enough space: needs $((need / 1024)) MB plus 5 GB spare, $((free / 1024)) MB free"
      echo "Copying $((need / 1024)) MB to another disk..."
    fi
    mv -T -- "$real" "$target"
    ln -s -- "$target" "$real"
  fi

  fix_access "$target"
  echo "Shared: $target"
done
```

</details>

### clip-to-agent

Needs `wl-clipboard` on Wayland or `xclip` on X11. `notify-send` is optional.

<details><summary>~/.local/bin/clip-to-agent</summary>

```bash
#!/bin/bash
# Save the clipboard image where the agent can read it, then put its path in the clipboard.
# Bind it to a key. The agent itself never gets access to the clipboard.
set -euo pipefail

DIR=${CLIP_TO_AGENT_DIR:-/srv/work/clipboard}
KEEP=50

say() { notify-send -a clip-to-agent "Clipboard to agent" "$1" 2>/dev/null || true; echo "$1"; }

if [ "${XDG_SESSION_TYPE:-x11}" = wayland ]; then
  types() { wl-paste --list-types; }
  get()   { wl-paste --type image/png; }
  put()   { wl-copy; }
else
  types() { xclip -selection clipboard -t TARGETS -o; }
  get()   { xclip -selection clipboard -t image/png -o; }
  put()   { xclip -selection clipboard -i >/dev/null 2>&1; }
fi

types 2>/dev/null | grep -qx image/png || { say "No image in the clipboard"; exit 1; }

mkdir -p "$DIR"
file=$DIR/clip-$(date +%Y%m%d-%H%M%S-%N).png
get >"$file"
[ -s "$file" ] || { rm -f -- "$file"; say "Could not read the image"; exit 1; }
chmod 640 "$file"
printf %s "$file" | put

# Keep only the newest images.
find "$DIR" -maxdepth 1 -type f -name 'clip-*.png' -printf '%f\n' | sort -r | tail -n +$((KEEP + 1)) |
  while read -r old; do rm -f -- "$DIR/$old"; done

say "Path copied: $file"
```

</details>
