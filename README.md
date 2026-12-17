# My dotfiles

This directory contains the dotfiles for my system

## Requirements

A Debian-based system, and `git` to check out the repo. On a fresh install your
user may not be in the `sudo` group yet, so install `git` as root:

```
su -c 'apt install -y git'
```

The vendor repositories `setup` adds are all HTTPS. APT handles HTTPS itself,
but needs `ca-certificates` to check the servers, and a Debian install
without the standard system utilities lacks it; the `apt-https` setup step
installs it before the package lists are updated.

## Installation

Check out the `dotfiles` repo in your `$HOME` directory and run `setup`.

```
git clone https://github.com/brog45/dotfiles.git ~/dotfiles
cd ~/dotfiles
./setup
```

`setup` first makes sure you are in the `sudo` group. If you are not, it asks
for the root password to add you, then for your own password to continue with
the new group. It then runs the scripts in `setup.d/` in the order
`setup.d/_order.txt` lists them.

`setup` first names the host and the profiles it is using. The terminal then
shows one line per step and whether it succeeded; the steps' own output goes
to `~/dotfiles-setup.log`, after that of earlier runs. When a step fails,
`setup` stops and points to the log. Steps still ask on the terminal
when they need you: a GitHub or Tailscale login, a password for jeeves,
whether to merge a folder that has files into Syncthing.
Packages are installed without asking; to review the list first, run
`setup.d/install-packages-leaves -i`. Before the first `sudo` that needs your password, `setup`
says which step wants it, and then keeps sudo from asking again for the rest
of the run.

To run only some steps, name them, and they run in the order given:

```
./setup ssh-key github-ssh-key
```

Each script can also be run on its own, and is meant to be safe to rerun.
Log out and back in afterwards to pick up the `docker` group.

To add a step, drop an executable script into `setup.d/` and add its name to
`setup.d/_order.txt` where it should run. The list takes `#` comments, so it
can say why a step goes where it does. `setup` refuses to run anything if a
script is missing from the list or a listed name has no executable script.
A step that may need the user sources `lib/terminal` and sends its prompts to
fd 3, which is the terminal under `setup` and stdout when run on its own.

## Dotfiles in your home directory

The `install-stow` setup script links files into your home directory with GNU
Stow, from `stow/` at the repo root (every machine), from `stow/` in each of
the machine's profiles, and from `hosts/<hostname>/stow/`. For example,
`profiles/desktop/stow/.local/bin/rdp-tunnel` becomes
`~/.local/bin/rdp-tunnel`. A file may be in only one of these trees.

Stow links only the files (`--no-folding`), creating real directories for
them. To move a file to another tree, `git mv` it and rerun `install-stow`:
it first removes the broken links into the repo that the move left behind.
Links to a file deleted from every tree stay behind, broken, until you remove
them.

## Profiles

A profile is a set of lists and config that several machines share. `dev` has
the command-line tools and services (Docker, Syncthing, Tailscale) that the
workstations and jeeves all use; `desktop` has the graphical apps, fonts and
settings, and `laptop` what only the laptops need. Each lives in
`profiles/<profile>/` and may hold any of
`packages-leaves.txt`, `packages-leaves-exclude.txt`, `flatpaks.txt`,
`alternatives.txt`, `vscode-extensions.txt`, `syncthing-folders.txt`, an
`etc/` tree, a `stow/` tree and an `avatar.txt`.

A machine builds on the profiles named in `hosts/<hostname>/profiles.txt`, one
per line. A name with no `profiles/` directory is an error, not skipped.

The setup steps that install desktop apps (flatpaks, VS Code and its
extensions, the FiraCode Nerd Font) skip on a machine with no desktop
environment installed, whatever its profiles. The ones that configure a
desktop or an app skip when it is missing. The `install-opa` step, which puts
Open Policy Agent's release binary in `/usr/local/bin` because Debian and
Ubuntu do not package it, runs only on hosts with the `dev` profile.
`do-updates` reruns it, so opa is updated along with everything else.
`do-updates` also updates Immich and Kiwix where they are set up (see below),
and prints a `# ...` heading before each command, so you can tell whose output
is whose.

## System config

Files under `etc/` in a host's profiles and in `hosts/<hostname>/` are copied
into `/etc` at the same paths by the `install-etc` setup script. Where both
have the same file, the host's wins. Use drop-in directories such as
`/etc/systemd/logind.conf.d/` rather than replacing a package's own config
file. A unit file in `etc/systemd/system/` that has an `[Install]` section is
enabled, and started when it is new or changed. jeeves uses one,
`mnt-backups.mount`, to mount its USB backup disk at `/mnt/backups` whenever
it is plugged in, without boot waiting for it.

A file named `linger` in a host's profiles or `hosts/<hostname>/` makes the
`linger` setup script let your user services run with nobody logged in
(`sudo loginctl enable-linger`). jeeves has one, for the tmux running its
Claude Code environments and for ssh-fetch-mail's timers.

## Syncthing

The `syncthing` setup script adds Syncthing to your startup applications,
starts it, and syncs the folders listed in `syncthing-folders.txt`, from the
machine's profiles and `hosts/<hostname>/`, with jeeves, the hub. On jeeves,
Syncthing starts at boot instead, with nobody logged in: the script enables the
package's system service for your user (`syncthing@brogers`, logging to the
journal rather than `syncthing.log`) and removes the autostart entry, first
stopping any Syncthing that the service did not start. Each folder
joins jeeves's folder whose label is the directory's name, wherever jeeves
keeps it. The script adds the machine to jeeves over SSH (with the key from
`jeeves-ssh-key`) and makes jeeves an introducer, so the other machines that
share those folders with jeeves are added too. A folder that is not synced
yet but already has files (on a fresh install it is empty) is listed, and you
are asked whether to merge it into jeeves's; if not, it is skipped until a
rerun. A merge keeps a file that differs on both sides as a `.sync-conflict`
copy. Nothing is ever deleted. Each listed folder ignores `.git` and
`node_modules` directories, so they stay on each machine: the script adds
`(?d).git` and `(?d)node_modules` to the folder's ignore patterns when
missing, after any patterns it has, which are kept. Ignore patterns are per
machine, so this is done on every machine, jeeves included, on every run. On
jeeves itself it only does that, restricts networks as below and sets up the
service; away from the home network it does that for the folders synced
already. Syncthing connects only over the home LAN and Tailscale: the script
turns off global discovery, relays and NAT port mapping, limits each other
device in the config to the home LAN, `100.64.0.0/10` and
`fd7a:115c:a1e0::/48` (`allowedNetworks`, enforced in both directions), and adds
`tcp://<name>.<tailnet>.ts.net:22000` beside its `dynamic` address, which then
finds it only on the LAN. The home LAN's network (that of jeeves's default
route) and the tailnet's name are looked up on jeeves over SSH, because this
machine may be on another network or not on Tailscale yet; so away from home
the options are still turned off, but the devices wait for a rerun from home.
If jeeves is not on Tailscale, the script warns and adds no such addresses
until a rerun. A network it added stays if the LAN's changes. A device jeeves
introduces later gets this on the next run; one that does not run the script,
such as pinelet or Zehn (Android), has to be set up by hand. A machine's record of
what jeeves has can go stale, so that the web UI shows jeeves out of sync
while every folder is up to date, and rescanning or restarting does not help.
When jeeves is connected, both are idle, and this machine thinks jeeves needs
items in a folder that jeeves says it needs nothing in, the script lists them
and offers to restart Syncthing with `--reset-deltas`, which has every
connected machine send its full index again without changing any files. The
automated test cannot fake that state, so this part has been checked only on
a real machine. The `dev` profile
lists `~/Documents`, `~/Dropbox`, `~/Music` and `~/Pictures`.

When the web UI says another machine is out of sync, `./syncthing-need
DEVICE` (a device's name or the start of its ID) shows what this machine
thinks it still needs: each shared folder's completion, and the items grouped
by their first two directory levels, largest first. `-n GROUPS` shows more
groups (default 15); `-a` lists every item.

## User picture

The `user-avatar` setup script sets your picture on the login and lock
screens (GNOME and COSMIC) to the image that `avatar.txt` names, from the
machine's profiles or `hosts/<hostname>/`, the host's winning. A leading `~`
means your home directory. The picture stays out of the repo, so the step
skips with a warning until it exists. The `desktop` profile has one.

## Zen browser settings

The `zen-settings` setup step sets the keyboard shortcuts, preferences and
theme saved in `zen/` in every Zen profile. Like the lists, `zen/` can be at
the repo root, in a profile or in `hosts/<hostname>/`, and where more than
one sets the same shortcut or preference, the host's wins over its
profiles', which win over the root's. Each `zen/` may have a
`shortcuts.txt`, a `prefs.js`, a `user.js` and a `prefs-ignore.txt`
(`lib/zen` describes them); the `desktop` profile has all four.

Each setting is set once, like changing it in Zen's settings, so it can
still be changed there. The exception is `user.js`, which goes in the
profile's `user.js`: Zen applies it on every start, so those choices hold
even if Zen's defaults change, and a change in Zen's settings lasts only
until it restarts. A preference whose value is Zen's default belongs there,
since Zen drops it from `prefs.js`. Zen overwrites them while it is running, and has no
profile until it first starts, so then the step leaves them pending, and
`~/.bashrc.d` sets them in the first new shell after Zen is closed. The
`zen-settings` script (stowed from the `desktop` profile) does the same by
hand.

After changing a shortcut or setting in Zen, run `./update-zen-settings` to
save them. Like the other update scripts, it writes only
`hosts/<hostname>/zen/`: what differs from what the root and profiles set.
To learn Zen's default shortcuts, it starts Zen once on a throwaway profile,
without a window, after each Zen update. It updates the values in the
host's `prefs.js`, and removes the ones back at their defaults or at the
shared value. Most of the other preferences Zen saves are its own state, so
it asks about each one not saved yet or matched by a `prefs-ignore.txt`:
save it, ignore it from then on, or ask again next time. It points out
settings another host saved too; to share them, move them to a profile or
the root by hand.

## Immich on jeeves

The `immich` setup step installs the Immich photo server on a host whose
`hosts/<hostname>/immich/` has a `compose.yaml`, which only jeeves has. It is
reached only over the tailnet, at `https://immich.<tailnet>.ts.net`: a
Tailscale container in the same compose project joins the tailnet as its own
machine, `immich`, and serves Immich with a Tailscale HTTPS certificate
(`tailscale-config/serve.json`). No port is open on jeeves itself.

Everything Immich needs is in `/srv/immich`, so it runs on its own: nothing
there refers to this repository, which could be deleted without affecting it.
The step copies each file under `hosts/jeeves/immich/` to the same path in
`/srv/immich`, replacing a copy that differs, so make changes in the repository
and rerun `setup immich`. A file deleted from the repository stays in
`/srv/immich` until you remove it. Next to them are the data directories
(uploads, database, machine-learning cache, Valkey, Tailscale's login), all
readable only by you.

The settings are in `/srv/immich/.env`. The step writes it if it is missing,
and adds any of these it lacks, keeping the rest:

- `PICTURES_LOCATION`, `~/Pictures` by default, mounted read-only at
  `/mnt/pictures`, so Immich can show it as an external library without
  copying the originals.
- `DB_PASSWORD`, a random one. If the database exists already, the step stops
  instead: the database only accepts the password it was created with. Keep
  `.env`, and back it up with the data.
- `TS_AUTHKEY`, a Tailscale auth key, needed only until the `immich` machine
  first logs in; its login is then kept in `/srv/immich/tailscale`. Use a
  tagged key, so that the machine's key does not expire. Until then the step
  asks for one, and without one leaves Immich stopped.

It then starts Immich with `docker compose up -d`, which recreates only the
containers whose config changed, and waits for them to be healthy. Docker
restarts them at every boot. The Tailscale container counts as healthy only
once its machine has logged in, so an auth key that does not work makes the
step fail, and it says to put a working one in `.env`. The step does not
update the images to newer versions; `setup.d/immich --update` does, which
`do-updates` runs: it pulls newer images for the tags `compose.yaml` names,
such as `v3`, so Immich stays within its major version. Where Immich is not
set up yet, `--update` does nothing.

## Kiwix on jeeves

The `kiwix` setup step installs the Kiwix offline-content server
(`kiwix-serve`), which serves the `.zim` files in `/srv/kiwix/data` (offline
copies of Wikibooks, Wiktionary and the like), the same way the `immich` step
installs Immich: on a host whose `hosts/<hostname>/kiwix/` has a
`compose.yaml`, which only jeeves has, reached only over the tailnet, at
`https://kiwix.<tailnet>.ts.net`, through its own Tailscale container and
machine, `kiwix`. Everything it needs is in `/srv/kiwix`, readable only by
you, and the step installs the repository's files there as the `immich` step
does. `kiwix-serve` only reads the `.zim` files when it starts, so restart it
after adding one by hand (`docker compose restart kiwix-serve` in
`/srv/kiwix`); the step restarts it after a download.

The settings are in `/srv/kiwix/.env`, which the step fills in:

- `KIWIX_VERSION`, the `kiwix-serve` release to run. `kiwix-serve` publishes
  no tag for a major version alone, so the step sets it to the newest 3.x
  release on ghcr.io, and `setup.d/kiwix --update`, which `do-updates` runs,
  moves it to the newest one there. It never moves to a 4.x on its own, since
  that might need the `.zim` files converted; it says when there is one.
- `TS_AUTHKEY`, as for Immich. The step takes the key in `/srv/immich/.env`
  if there is one, which works only if that key is reusable and has not
  expired; otherwise it asks.

`download.txt` lists the `.zim` files to fetch from download.kiwix.org. The
step downloads each one `data/` lacks, resuming a download cut short, and
checks it against the SHA-256 Kiwix publishes beside it. It never deletes a
`.zim` file, listed or not. Kiwix keeps only its newest editions, so the URLs
listed now return 404; the backup's copies (see below) are what restore those
files.

## Claude Code Remote Control on jeeves

The `claude-rc-panes` setup step starts Claude Code's Remote Control
(`claude rc`) at boot in each directory that `claude-rc-dirs.txt` lists (in
a host's profiles or `hosts/<hostname>/`; only jeeves has one), so they can
be driven from claude.ai/code or the Claude app. It enables a systemd user
service that runs `claude-rc-panes --boot`, which, once the network is up
(`claude rc` exits at once without it), opens the byobu session `claude-rc`
with a pane per directory, in the list's order, and types `claude rc` into
each pane's shell. Lingering (see above) lets it run with nobody logged in,
and `byobu` attaches to it.

To work in another directory for a while, without it starting again after a
reboot, run `claude-rc-pane-add DIR` (stowed in `~/.local/bin`, like
`claude-rc-panes`), which adds a pane for it to the session; with
`--restart`, it restarts the Remote Control running in a directory's pane.
Close a pane to stop its Remote Control for good. `claude-rc-panes` runs
`claude-rc-pane-add` on the listed directories and those of the session's
panes.

Run `claude-rc-panes` to start Remote Control again wherever it has stopped:
in its pane, whether listed or added, or, for a listed directory whose pane
was closed, in a new one. It leaves alone the ones running, a pane busy with
something else, and a directory whose Remote Control runs outside the
session. When one stops, its pane goes back to the shell, with the error on
screen, so after logging in again with `claude auth login`, run
`claude-rc-panes`. `claude-rc-panes --restart` restarts the running ones too,
for instance to pick up a Claude Code update; it ends the sessions they are
running.

## Backing up and restoring a host

`./backup-host` backs up what `setup` cannot rebuild on a host, so that a new
install comes back as the same machine: the items its
`hosts/<hostname>/backup.txt` lists, which only jeeves has (SSH host and user
keys, Tailscale and Syncthing identities, Immich, Kiwix, `~/Maildir`,
`~/src`, `~/.config`, Claude Code's `~/.claude`, and this repo's `todo.md`,
which git ignores). Each goes to
`/mnt/backups/<hostname>/<item>.tar.zst.age`, compressed with zstd and
encrypted with age. A new archive replaces the last one only once it is
complete, and an interrupted run deletes the one it was writing. The first
run makes the key pair there and asks for a passphrase for the private key;
after that, backing up needs none, and the check at the end, which decrypts
and lists each new archive, asks for it once (`--no-verify` skips it). Name
items to back up only those. Immich and Kiwix
are each stopped while they are archived, and started again as soon as they
are. `--final` is for the last backup before a reinstall: it also stops the
ssh-fetch-mail timers, waiting for a fetch already running to finish, and
leaves them, Immich and Kiwix stopped. It needs `age` and `zstd`.

Kiwix's `.zim` files are left out of its archive: they are compressed already
and hold nothing secret, so `backup-host` copies them as they are to
`/mnt/backups/<hostname>/kiwix-zim/`, unencrypted and with no previous copy
kept. A file whose size and modification time match its copy is not copied
again, and a copy whose file is gone from `/srv/kiwix/data` is deleted, unless
that directory has no `.zim` files at all, so an empty one never wipes the
copies. The check at the end compares the sizes of the new copies.

On a new install, the setup steps that set each thing up restore it first,
asking for the passphrase once: `restore-config` (`~/.config`, keeping files
already there), `immich`, `kiwix` (with its `.zim` files), `ssh-key`,
`ssh-host-keys` (after asking),
`syncthing` (its identity and config, not its database, so that it fetches
the folders back rather than deleting them elsewhere), `tailscale` and
`restore-home` (`~/Maildir`, `~/src`, `~/.claude`, `todo.md`). A step
restores only what is not set up yet, and each item at most once, so
rerunning `setup`, or running it on the machine backed up, restores
nothing. Without the drive, the steps that would otherwise give the machine
a new identity stop; set
`DOTFILES_NO_RESTORE=1` to set it up afresh. `lib/backup` has the details,
`docs/jeeves-restore.md` the plan for moving jeeves into a VM, and
`docs/moxie.md` the decisions for moxie, the Proxmox host it moves to.

## Updating the lists

Each list `setup` installs from comes in up to three parts:

- a shared file at the repo root, such as `packages-leaves.txt`, installed on
  every machine and edited by hand;
- a file of the same name in each of the machine's profiles, also edited by
  hand;
- an optional file of the same name in `hosts/<hostname>/`, installed only on
  that machine.

`setup` installs all of them. For `alternatives.txt` the order matters: a
profile's choices override the shared file's, and the host's override both.

After installing or removing software, regenerate this machine's host files:

```bash
./update-packages-leaves     # apt packages you chose to install
./update-flatpaks-list       # flatpaks
./update-vscode-extensions   # VS Code extensions
./update-alternatives-list   # alternatives you set by hand
```

Each writes only `hosts/<hostname>/`: what this machine has beyond the shared
file and its profiles. To give several machines something, move its line into
a profile they share, or into the shared file for every machine. The scripts
point out entries another host lists too, and shared or profile entries this
machine is missing. `packages-leaves-exclude.txt` works the same way. Set
`DOTFILES_HOST` to use another name than `hostname -s`.

## Tests

`tests/setup-test` checks `setup` itself with fake steps in a throwaway copy
of the repo: the step list checks, progress lines and run times, the log, and
stopping at a failed step. It needs no root and takes a few seconds.

`tests/install-stow-test` checks the `install-stow` setup script in a throwaway
home directory: stowing from the root, profile and host trees, and upgrading
links left by the old `base/` package or by moving a file between trees. It
needs GNU Stow and takes about a second.

`tests/immich-test` checks the `immich` setup script, installing jeeves's
Immich into a throwaway directory behind a fake `docker`: a fresh install,
rerunning, replacing an edited copy, filling in a `.env` that lacks settings
while keeping the ones it has, refusing to make a new password for an existing
database, and doing nothing on other hosts. It needs no root or Docker, and
takes under a second.

`tests/kiwix-test` checks the `kiwix` setup script the same way, behind a fake
`docker` and a fake `curl` that serves ghcr.io's tag list and `.zim` files: a
fresh install with nothing to serve, taking Immich's Tailscale auth key,
picking the newest 3.x release, downloading only the files missing, checking
their SHA-256, never deleting a `.zim` file, rerunning, `--update`, and doing
nothing on other hosts. It needs no root, Docker or network, and takes under a
second.

`tests/claude-rc-panes-test` checks `claude-rc-panes`, `claude-rc-pane-add`
and the `claude-rc-panes` setup step in a throwaway copy of the repo, with a
real byobu server on a throwaway socket and a fake `claude` and `systemctl`: a
pane per directory, rerunning, starting again one that stopped or whose pane
was closed, `--restart`, leaving alone a busy pane, one started with
`exec claude rc` and one running outside the session, a missing directory, one
that fails at start, as when logged out, and adding a pane for another
directory (and restarting it), which `claude-rc-panes` starts again but does
not make again once closed. It needs byobu and tmux, and takes about 20 seconds.

`tests/syncthing-test` checks the `syncthing` setup script with two throwaway
Syncthing instances, one standing in for jeeves behind a fake `ssh`: pairing
the devices, joining jeeves's folders by label, asking before merging a folder
that has files, rerunning, refusing a folder already synced under another
ID, adding the ignore patterns, keeping any others, on both machines and away
from home, and enabling jeeves's system service, behind a fake `sudo` and
`systemctl`. It needs Syncthing, `jq` and `curl`, and takes about 8
seconds.

`tests/backup-test` checks `backup-host` and the setup steps that restore
from its backups, as jeeves, in throwaway directories behind a fake `sudo`,
`docker`, `systemctl`, `tailscale` and `curl`: backing up a machine and
restoring onto a fresh one, copying Kiwix's `.zim` files and deleting stale
copies, keeping what is there already, never restoring twice or on the
machine backed up, and stopping without the drive only where a new identity
would result. It needs `age` and `zstd`, and takes a few seconds.

`tests/syncthing-restore-test` checks, with two throwaway Syncthing
instances, that Syncthing given back only its identity and config, as
`setup` restores it, fetches a folder's files again from another machine and
deletes nothing there. It needs Syncthing and `jq`, and takes about 15
seconds.

`tests/packages-leaves-docker-test` checks `update-packages-leaves` and
the `install-packages-leaves` setup script in fresh Docker containers. It needs
Docker access (the `docker` group) and takes about 15 minutes.
