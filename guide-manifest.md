# The manifest

`wormhole.toml` is the box's whole recipe. Parsing refuses what it does
not understand: an unknown key, another version, a malformed digest or an
unknown agent is an error, never a guess.

The source of truth for these semantics is
[`manifest.rs`](https://github.com/naborka/wormhole/blob/dev/crates/wormhole-core/src/manifest.rs);
this page follows it.

## Shape

Two keys at the top, then one table per concern:

```toml
version = 1
name = "Alphaca"          # optional; what `wormhole ps` calls this box

[image]                   # what gets built — changing anything here rebuilds
[agent]                   # who runs, and what it reads before starting
[access]                  # what the box can reach
[runtime]                 # how the box is made, and what it leaves behind
[limits]                  # what it may use of the machine
[env.NAME]                # one table per environment variable
```

TOML reads a top-level key written *below* a header as part of that
table, so `version` and `name` belong above the first `[table]`. No two
tables share a key spelling, so a misplaced line lands on a field that
does not exist and is refused by name.

### `role` — a manifest that carries no recipe

A workspace can hand its box to a [role](guide-roles) instead of describing
one, in which case that line is the whole file:

```toml
version = 1
role = "github:you/alphaca-java@<40 hex characters>"
```

`role` names the recipe *instead of* carrying one, so it may not appear
beside `[image]` — both together is refused rather than merged. An
explicit `--role` still beats it: the flag is you speaking, the file is a
default.

## `[image]` — what gets built

The digest of this table, and nothing else, names the built image. Change
a line here and the next `wormhole build` builds. Change one anywhere else
and it does not.

```toml
[image]
base = "https://example.invalid/rootfs.tar.gz"
base_sha256 = "<64 lowercase hex>"
package_sources = ["http://dl-cdn.alpinelinux.org/alpine/v3.22/main"]
packages = ["bash", "nodejs", "npm", "git", "ca-certificates"]
build = ["npm install -g @anthropic-ai/claude-code"]
```

For a real base and a real digest, run `wormhole init` — the
[quickstart](guide-quickstart) prints what it writes. A URL and a digest are
kept in one place in this repository so they cannot go stale in four.

| Key | Meaning |
|---|---|
| `base` | URL of the base rootfs tarball (`file://` works too) |
| `base_sha256` | That tarball's digest, 64 lowercase hex. Verified before extraction — the only thing standing between a URL and arbitrary code in the box |
| `package_sources` | Written to `/etc/apk/repositories` before installing. `http` is fine: `apk` verifies package signatures, and a fresh rootfs has no CA store yet |
| `packages` | `apk add`, once, at build time |
| `build` | Shell lines run in the image after the packages, in order, stopping at the first failure |

## `[agent]` — who runs

```toml
[agent]
run = "claude"
model = "claude-fable-5"
instructions = "ROLE.md"
preflight = "hooks/preflight.sh"
```

| Key | Meaning |
|---|---|
| `run` | Which agent wormhole launches. Only `claude` is known; it starts with permission prompts bypassed, because the box holds the line. Absent means a box with no agent |
| `model` | Becomes `ANTHROPIC_MODEL` in the box |
| `instructions` | A file beside the manifest, appended after the built-in instructions so it wins where they disagree |
| `preflight` | A script beside the manifest, seeded into the box home and run before the agent starts; the agent then replaces the shell. A failing hook stops the box |

## `[access]` — what the box can reach

```toml
[access]
grants = ["~/.claude/.credentials.json", "~/.ssh"]
dns = "1.1.1.1"
network = "host"     # or "none"
broker = false
host_ca = false
```

| Key | Meaning |
|---|---|
| `grants` | Host paths the box may see, bound at their host paths. `~` expands to your home. Symlinks, `..` and workspace overlap are refused |
| `dns` | The one resolver the box may use. Absent means no DNS at all |
| `network` | `"host"` (default) or `"none"` — see below |
| `broker` | `false` (default) or `true` — reach the API through the host, holding no credential |
| `host_ca` | Mounts the host's CA bundle read-only over `/etc/ssl/certs/ca-certificates.crt` in the box, **and points every TLS client in the box at it** — most do not read it unless told to, and Node, which the agent is, never reads one at all. For networks that intercept TLS with their own CA. Off by default — see [what the box can reach](guide-access) |

Each field defaults to the permissive answer — an agent that cannot reach
the model cannot work — and each is one line away from the tighter one.

### `network` and `broker`

```toml
[access]
network = "none"       # the box gets a namespace holding only loopback
broker = true          # and reaches the API through the host
```

`network = "none"` gives the box a network namespace of its own with
nothing in it but loopback. Connecting anywhere off the machine fails
because **there is no route**, not because something filtered one.

On its own that also stops the agent reaching the model, which is why the
default is `"host"`. `broker = true` is the other half: the host runs
`wormhole broker`, holds the credential, and the box talks to a socket
bound into it. The pair is the design's whole point — see
[the broker](guide-broker).

## `[runtime]` — how the box is made

```toml
[runtime]
rootfs = "copy"      # or "readonly"
snapshot = false
```

### `rootfs`

`"copy"`, the default, gives each box a `cp --reflink` copy of the image
and deletes it on exit. On Btrfs or XFS that is free; on ext4 it is a full
physical copy of the image on every start.

`"readonly"` binds the cached image itself instead, with a small tmpfs
seeded from the image over `/etc` and `/var`. There is no copy at all, so
start time stops scaling with image size. The trade is real: the box can no
longer `apk add` anything at run time.

### `snapshot`

Takes a reflink copy of the workspace before the box starts and prints
what changed when it exits:

```
workspace: 3 files changed
  added   src/broker.rs
  changed Cargo.toml
  removed notes.txt
```

An untouched workspace says `workspace: unchanged`. A long list is capped
at twenty and the rest counted — `… and 5 more` — never truncated in
silence.

Off by default, and deliberately: where the filesystem cannot reflink, an
honest snapshot is a full physical copy of your tree on every single box
start. Wormhole refuses to pay that silently.

## `[limits]` — what it may use

```toml
[limits]
cpu = "1.5"        # cores' worth of runtime, not a pinning
memory = "512M"    # also "2G", or plain bytes
pids = 256         # the cheap answer to a fork bomb
```

cgroup v2 caps, applied to the box and not to the process reporting on it.
A limit that cannot be applied **stops the box** — a manifest that asked
for a ceiling and silently got none is the exact failure the limit exists
to prevent. Applying them needs a delegated cgroup hierarchy; `wormhole
doctor` says whether your host has one.

## `[env.NAME]` — the environment

The box's environment is exactly the variables the manifest declares.
An undeclared host variable never reaches the box.

```toml
[env.ANTHROPIC_API_KEY]
default = ""              # host's value wins; empty if the host has none

[env.SHELL]
fixed = "/bin/bash"       # the host's value is ignored
```

`default` is for things that describe you (keys, tokens). `fixed` is for
things that describe the box — your host `SHELL` is a path that does not
exist in there.

`TERM` is the one key wormhole helps with. It is only a name: every curses
program turns it into a description by looking it up, and the box carries
only the descriptions its image ships — so a bare host `TERM` of
`xterm-ghostty` names a terminal nothing in there can find.

So declare it with `default`, and wormhole makes that safe: on every box
start, and on every `wormhole attach`, it copies your terminal's own
compiled description out of the host's terminfo database into the box home,
where ncurses reads it without being told. Your real `TERM` then reaches
the box and resolves in it. When there was no description to copy — a
`TERM` the host itself cannot describe — wormhole drops it, and the
`default` you declared is what the box is told. Name one the image
certainly carries, such as `xterm-256color`.

## `version`

`version = 1`. A manifest claiming any other is refused by name:

```
wormhole: this wormhole reads manifest version 1, not "v1alpha1"
```

The key exists for exactly that case. An *added* key is already caught
without it — unknown keys are refused — but a *renamed* one would surface
as a heap of unknown-field errors instead of "your wormhole is too old".


## What a second run does

`wormhole build` hashes `[image]`, looks for an image under that digest,
and stops there if it exists:

```
$ wormhole build
image ready: ~/.local/share/wormhole/images/8f3c…
```

Nothing is fetched, nothing is installed. The base tarball is cached
separately under its own digest, so a changed package list never refetches
it and a changed grant never reinstalls anything.

`wormhole box` builds the same way when there is no image yet, and says so
before it starts. An image is what a box is made of, so nothing asks you
to go and make one first; `wormhole build` is only how you pay that cost
when it suits you rather than at your next start. Two starts wanting the
same image is fine: the second waits for the first and then uses what it
built. What a box *does* redo on every start:

- copies the image into a throwaway root (free on Btrfs and XFS, a full
  copy on ext4, skipped entirely with `[runtime] rootfs = "readonly"`)
- re-seeds the instructions file, the preflight hook, the Claude Code
  config and the status line into the kept home, so a manifest edit or a
  wormhole upgrade takes effect at once

The kept home itself survives — one per box — so history, settings, logins
and installed toolchains carry over every time that box starts again. A
workspace holds as many boxes as you make; see [boxes](guide-boxes).

## The two caches

```
~/.local/share/wormhole/bases/<sha256 of tarball>    # extracted rootfs
~/.local/share/wormhole/images/<sha256 of [image]>   # after packages + build
```

Editing `[image]` builds a *new* image beside the old one; the old one is
not reclaimed, because nothing records which manifest built it.
`wormhole gc` reports both with their size and says so.
