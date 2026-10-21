# Quickstart

## 1. Write a manifest

```sh
wormhole init
```

`wormhole.toml` in your workspace root is the whole recipe: the image, the
agent, and everything the box may reach. `init` writes a working one —
Alpine, Node, Claude Code, the host's network, and no login of yours in
the box: the first start asks you to `/login` inside it, and the box
keeps that login in its own home from then on (see
[credentials](guide-credentials) for the two ways to hand yours in):

```toml
# Written by `wormhole init`. The whole recipe for this workspace's box.
# Every key: https://naborka.github.io/wormhole/guide/manifest.html

version = 1

# Change anything here and the next start rebuilds the image.
[image]
base = "https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/alpine-minirootfs-3.22.2-x86_64.tar.gz"
base_sha256 = "412454ed98025ad9cd910d13f3d448b184e81502baa83180e89f98d0f13674be"
package_sources = [
  "http://dl-cdn.alpinelinux.org/alpine/v3.22/main",
  "http://dl-cdn.alpinelinux.org/alpine/v3.22/community",
]
# The GNU ones replace BusyBox's: agents write GNU flags, BusyBox refuses them.
packages = [
  "bash", "nodejs", "npm", "git", "ca-certificates",
  "grep", "findutils", "sed", "coreutils", "diffutils", "gawk", "tree", "tar",
  # Zoneinfo: without it TZ names fall back to UTC.
  "tzdata",
]
# Shell lines, run as root while the image is built.
build = ["npm install -g @anthropic-ai/claude-code"]

# A file the build would otherwise fetch: wormhole fetches it on the host,
# checks the digest, and binds it read-only under /tmp. Put these tables
# after every plain [image] key.
#
# [[image.artifact]]
# url = "https://example.test/tool.tar.gz"
# sha256 = "<64 lowercase hex characters>"
# into = "/tmp/tool.tar.gz"

[agent]
run = "claude"

# The box is on the host's network. Everything else of yours is opt-in.
[access]
# Host paths the agent may read and write.
# grants = ["~/some/path"]
# Leave out to use the host's own resolver.
dns = "1.1.1.1"
# "none": /login in the box. "copy": your login, copied in once.
# "share": your login file, bound read-write.
# credentials = "none"
# Trust the host's CA bundle too, for networks that intercept TLS.
host_ca = true

# A variable reaches the box only when declared here or by --env.
# `default`: host's value wins when it has one. `fixed`: never overridden.
# `ask = true`: asked once, kept for every box, and masked.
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
wormhole box --run grok   # which CLI; omit to pick
wormhole box --new --as <name>  # another box, under a name you pick
wormhole box --id <id|name>     # that exact box, whenever
wormhole ps               # running boxes
wormhole ps --all         # every box this host keeps, running or idle
wormhole ps <id|name>     # one box, and the environment it runs under
wormhole attach <id|name> # a shell in a running box
wormhole attach <id> -- <cmd>
wormhole box --credentials copy  # this start: your login, copied in once
wormhole secret list      # values `ask = true` keeps, shared by every box
wormhole stop <id|name>   # end a running box from anywhere
wormhole rename <id|name> <new>  # call it something else
wormhole reset <id|name>  # keep the box, empty its home
wormhole remove <id|name>...  # take boxes away for good
wormhole gc               # what the data home holds, and what can go
```

`<id>` is the twelve-character ID `wormhole ps` prints; `<name>` is what
you called the box with `--as`. Every command takes either.

## 4. Or drive it from the panel

```sh
wormhole
```

A live list of every box, running and idle, most recently used first.
`Enter` does the one thing that row allows — join a running box's agent,
or start an idle one again in its own workspace. `d` stops a running box.
`n` makes another box here: pick a [role](guide-roles), then the CLI if that
role lists more than one, then a preview of what the box will see. `x`
removes a box and `r` resets one — both ask first, and `y` is the only
key that answers. `q` quits, or takes back a question.

```sh
wormhole box --role alphaca            # pick which CLI
wormhole box --role alphaca --run grok # skip the pick
```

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
is gone, a kept home nothing can start again and a lock whose box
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
- [Credentials](guide-credentials) — none, copy, or share
- [What the box can reach](guide-access) — the security model
