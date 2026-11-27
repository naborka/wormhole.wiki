# Quickstart

## 1. Write a manifest

```sh
wormhole init
```

This writes `wormhole.toml` in your workspace, the whole recipe for the
box: Arch Linux, Node, Claude Code, a network of its own, and no login of
yours. On
the first start you log in with `/login` inside the box, and the box
keeps that login. [Credentials](guide-credentials) shows the other two
ways.

```toml
# Written by `wormhole init`. The whole recipe for this workspace's box.
# Every key: https://naborka.github.io/wormhole/guide/manifest.html

version = 1

# Change anything here and the next start rebuilds the image.
[image]
# Arch Linux as it stood on one day: the build moves every package to the
# archive's snapshot of the date in package_sources. Move it to update.
base = "https://archive.archlinux.org/iso/2026.11.01/archlinux-bootstrap-2026.11.01-x86_64.tar.zst"
base_sha256 = "655bc99849b80859173fa39338a6c910185e952173f6a1a61526cfa34ab8339c"
package_sources = [
  "https://archive.archlinux.org/repos/2026/11/25/$repo/os/$arch",
  # Arch's own mirror of the archive: the same day, for when the first stalls.
  "https://umea.archive.pkgbuild.com/repos/2026/11/25/$repo/os/$arch",
]
# Live mirrors pacman asks first for each package and never for the list,
# so the day above still decides every version. The archive alone stalls
# on a whole image.
package_caches = [
  "https://geo.mirror.pkgbuild.com/$repo/os/$arch",
  "https://mirror.rackspace.com/archlinux/$repo/os/$arch",
]
# base: GNU tools, zoneinfo, CA store. diffutils is not in it.
packages = ["base", "diffutils", "nodejs", "npm", "git"]
# Shell lines, run as root while the image is built. `--offline` proves
# the two files below are all npm needs.
# npm 12 runs only the install scripts it is told to; Claude Code's
# links its native binary.
build = ["npm install -g --offline --allow-scripts=@anthropic-ai/claude-code /tmp/claude-code.tgz /tmp/claude-code-linux-x64.tgz"]

# A file the build would otherwise fetch: wormhole fetches it on the host,
# checks the digest, and binds it read-only under /tmp. Put these tables
# after every plain [image] key. Claude Code, pinned: the platform build
# is an optional dependency npm would otherwise fetch.
[[image.artifact]]
url = "https://registry.npmjs.org/@anthropic-ai/claude-code/-/claude-code-2.1.332.tgz"
sha256 = "8d8ac8379d14f7de86bff9c3a687d70c3f3487f734e7cda66f563da1fd176d36"
into = "/tmp/claude-code.tgz"

[[image.artifact]]
url = "https://registry.npmjs.org/@anthropic-ai/claude-code-linux-x64/-/claude-code-linux-x64-2.1.332.tgz"
sha256 = "1c89f2f1e0bee93742cff8de9181fc07c702ce0651f1492bb3b97487d3a84af1"
into = "/tmp/claude-code-linux-x64.tgz"

[agent]
run = "claude"

# The box has a network of its own: the internet, nothing of this
# machine. Everything of yours is opt-in.
[access]
# network = "host"  # this machine's network, every service on it in reach
# Host paths the agent may read. A relative path is in the workspace.
# grants = ["~/some/path"]
# And may write. ".git" lets it commit, and a hook it writes there runs
# in your own git.
# writable = [".git"]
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

# Without a locale glibc speaks ASCII.
[env.LANG]
fixed = "C.UTF-8"
```

`init` never overwrites a manifest. Every key is in
[the manifest](guide-manifest). Read [what the box can reach](guide-access)
before you add a grant.

## 2. Build the image (optional)

```sh
wormhole build
```

It fetches the base, checks its digest, installs the packages and runs
the build lines. Run it again and it prints `image ready` without doing
anything. Skip it and the first `wormhole box` builds instead.

## 3. Run the agent

```sh
wormhole box
```

The agent starts in a fresh copy of the image, in your workspace, in
your terminal. When it exits, the copy is deleted and its home stays.

The first start shows what the box gets and asks you to approve. It asks
again only when `wormhole.toml` changes, because the box can edit that
file. A manifest from `wormhole init` is already approved. With no
terminal to ask on, an unapproved manifest is refused.

Run `wormhole box` again later and you get the same box back, with its
history.

```sh
wormhole box -- sh               # your command instead of the agent
wormhole box --new --as api      # another box here, named api
wormhole box --run grok          # pick the CLI
wormhole box --credentials copy  # your login, for this start only
wormhole ps                      # what runs; --all for every box
wormhole attach api              # a shell in a running box
wormhole stop api                # end it; the home is kept
```

A box's id is the 12 characters `wormhole ps` prints. A name from `--as`
works everywhere an id does. [Boxes](guide-boxes) has the rest: rename,
reset, remove.

## 4. Or use the panel

```sh
wormhole
```

Every box, most recently used first. Enter joins a running box or starts
an idle one. `n` makes a new box: pick this workspace's manifest or a
role, then a CLI, then check the preview. `d` stops, `x` removes, `r` resets. The last two ask first, and
only `y` says yes. `?` lists every key.

## 5. Get disk back

```sh
wormhole gc                          # report only
wormhole gc --delete                 # remove what is proven dead
wormhole gc --delete --unreferenced  # and images no box uses
```

`gc` deletes only what it can prove is unused.
[Reclaiming](guide-boxes#reclaiming) explains how.
