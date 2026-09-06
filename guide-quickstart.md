# Quickstart

## 1. Write a manifest

```sh
wormhole init
```

`wormhole.toml` in your workspace root is the whole recipe: the image, the
agent, and everything the box may reach. `init` writes a working one —
Alpine, Node, Claude Code, no route off the machine, and no credential of
yours anywhere in the box: the agent reaches the model API through the
host-side [broker](guide-broker):

```toml
# Written by `wormhole init`. The whole recipe for this workspace's box.
#
# Every key is explained in the manifest reference:
# https://naborka.github.io/wormhole/guide/manifest.html

version = 1

[image]
# The rootfs this box is built from, verified against its digest before
# anything is extracted. Change either and the next start rebuilds.
base = "https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/alpine-minirootfs-3.22.2-x86_64.tar.gz"
base_sha256 = "412454ed98025ad9cd910d13f3d448b184e81502baa83180e89f98d0f13674be"
package_sources = [
  "http://dl-cdn.alpinelinux.org/alpine/v3.22/main",
  "http://dl-cdn.alpinelinux.org/alpine/v3.22/community",
]
packages = ["bash", "nodejs", "npm", "git", "ca-certificates"]
# Arbitrary shell, run on your machine while the image is built. This is
# the part `wormhole role show` puts in front of you before you trust
# somebody else's role.
build = ["npm install -g @anthropic-ai/claude-code"]

# Anything this build fetches for itself can be named here instead, and
# then wormhole fetches it on the host and checks its digest before the
# build box starts. The box opens no connection for it, so a network that
# intercepts TLS cannot break the build — and the version stops floating
# under a digest that says two images are the same.
#
# These tables belong after every plain key above: TOML reads `build` or
# `packages` written below one of them as part of *its* table.
#
# [[image.artifact]]
# url = "https://example.test/tool.tar.gz"
# sha256 = "<64 lowercase hex characters>"
# into = "/tmp/tool.tar.gz"   # /tmp, and nowhere else: it is a tmpfs, so
#                             # the finished image never carries the file

[agent]
run = "claude"

[access]
# Baseline is empty: this workspace and nothing else. The defaults hold
# the line — no route off the machine, and the model API reached through
# the host-side broker, so no credential ever enters the box. A grant is
# a host path the agent can read; add one only when you mean it.
# grants = ["~/some/path"]
# The resolver serves the build box's own fetches (npm above); the
# running box has no route to one and needs none.
dns = "1.1.1.1"
# Hosts the running box may reach over HTTPS through the broker. Exact
# names or one-level wildcards; empty means nothing is reachable.
# egress = ["crates.io", "static.crates.io"]
# Add what the host trusts to what the box trusts. On a network that
# intercepts TLS with its own CA — Cloudflare WARP, a corporate proxy — a
# fresh store rightly refuses it. This mounts the host's bundle and points
# every TLS client at it: most do not read one unless told to, and Node,
# which the agent is, never reads one at all. The build box gets it too.
#
# Adds rather than replaces: the image's own roots keep working. What the
# recipe can pin belongs in `[[image.artifact]]`, which needs no trust.
host_ca = true

# The box's whole environment: a variable reaches it only when declared
# here or by `--env` on `box`/`attach`. Every attach refreshes the
# declared ones from your shell — your exported value wins, the box's own
# survives, `fixed` never moves. `wormhole env <id>` shows what is set.
#
# Per variable: bare = carry the host's value · `default` = fallback when
# the host has none · `fixed` = the manifest's word, never overridden ·
# `required = true` = refuse to start without a value · `secret = true` =
# masked wherever wormhole prints it.
[env.TERM]
default = "xterm-256color"

[env.SHELL]
fixed = "/bin/bash"
```

Every key is in [the manifest reference](guide-manifest). Read
[what the box can reach](guide-access) before you add a grant.

`init` never writes over a manifest that is already there.

`wormhole help` is every command, the whole manifest and the update flow on
one page — worth reading once before the rest of this guide.

## 2. Build the image (optional)

```sh
wormhole build
```

Fetches the base rootfs, verifies its digest before extracting anything,
installs the packages, runs the build lines. Cached twice: the extracted
rootfs under its tarball digest, the finished image under a digest of
`[image]`. Run it again and it prints `image ready` without fetching or
installing anything. A changed grant never reinstalls; a changed package
list never refetches the rootfs.

Skipping this step is fine: the next `wormhole box` builds the image it
needs and says so. Run it by hand when you would rather wait for the fetch
now than at your next start.

## 3. Run the agent

```sh
wormhole box
```

The agent starts as PID 1 of a fresh copy of the image, in your workspace,
holding your terminal. When it exits, the copy is deleted.

Type it again later and you get the same box back, with its history and
whatever it installed. A folder holds as many boxes as you make — see
[boxes](guide-boxes).

```sh
wormhole box -- sh        # your command instead of the agent
wormhole box --new        # another box here, its own home
wormhole box --new --as <name>  # another box, under a name you pick
wormhole box --id <id|name>     # that exact box, whenever
wormhole ps               # running boxes
wormhole ps --all         # every box this host keeps, running or idle
wormhole usage            # the account's usage windows, with resets
wormhole attach <id|name> # second terminal into a running box (its agent)
wormhole attach <id> -- sh
wormhole allow <id|name> <host>  # let it reach one more host, live
wormhole deny <id|name> <host>   # take one back; no restart either way
wormhole secret list      # values `ask = true` keeps, shared by every box
wormhole stop <id|name>   # end a running box from anywhere
wormhole rename <id|name> <new>  # call it something else
wormhole reset <id|name>  # keep the box, empty its home
wormhole remove <id|name>...  # take boxes away for good
wormhole gc               # what the data home holds, and what can go
```

`<id>` is the twelve-character ID `wormhole ps` prints; `<name>` is what
you called the box with `--as`. Every command takes either.

While you talk to the agent, Claude Code's status bar shows what is left
of the account's usage windows — the session window, the weekly one, and
any per-model weekly window that binds sooner:

```
SESSION: 13%  FABLE: 78%  WEEKLY: 47%
```

The numbers are the account's, shared by every box, and are refreshed
from the host about once a minute; the box holds no credential and makes
no call for them. A reading that stops refreshing shows its age —
`(12m ago)` — rather than posing as current. A status line you configured
yourself in the home's `.claude/settings.json` is left alone.

## 4. Or drive it from the panel

```sh
wormhole
```

A live list of every box, running and idle, most recently used first.
`Enter` does the one thing that row allows — join a running box's agent,
or start an idle one again in its own workspace. `d` stops a running box,
and says so under the hints; on a box that is not running it says that
instead of doing nothing. `n` makes another box here: it lists every
launchable source (the workspace's manifest and each installed
[role](guide-roles)) and shows a full preview of what the box will see before
anything starts. `x` removes a box and `r` resets one — both ask first,
and `y` is the only key that answers. `q` quits, or takes back a question.

The same things, from anywhere and without the panel:

```sh
wormhole stop <id|name>
wormhole reset <id|name>
wormhole remove <id|name>
```

## 5. Reclaiming disk

```sh
wormhole gc                            # report only
wormhole gc --delete                   # remove what is proven dead
wormhole gc --delete --unreferenced    # and what no box here starts from
```

Wormhole deletes only what it can **prove**. A box directory whose process
is gone, a kept home whose workspace no longer exists and a lock whose box
is gone are all proven *dead*, and `--delete` takes them.

An image, a base or a fetched artifact that no box on this host starts
from is proven *unreferenced* — a weaker claim, because a recipe you have
built but never run a box from references nothing that can be counted. So
`--delete` leaves those and `--unreferenced` is what asks for them; the
report says how much more that flag would give back. One recipe that
cannot be read makes the whole answer *unproven* rather than deleting a
gigabyte on a gap in the evidence.

## Where to next

- [The manifest](guide-manifest) — every key, including the boundary ones
- [Boxes](guide-boxes) — several in one folder, resumable by id
- [Roles](guide-roles) — one recipe, any workspace
- [The broker](guide-broker) — the credential off the box for good
- [What the box can reach](guide-access) — the security model
