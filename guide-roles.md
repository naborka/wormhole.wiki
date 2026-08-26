# Roles

A role is a box recipe that is not tied to one workspace: a directory
holding a `wormhole.toml`, plus whatever that manifest names — an
instructions file, a preflight hook. Point wormhole at it from any
workspace.

```
my-role/
  wormhole.toml       # the recipe: image, agent, access, env
  ROLE.md             # persona, named by `[agent] instructions`
  hooks/preflight.sh  # runtime setup, named by `[agent] preflight`
```

This repository ships one role — `alphaca`, the role wormhole itself is
built with. Every other role lives in a repository of its own.

## The three ways to name one

`--role` takes exactly one of these, and tells them apart in this order:

| What you type | What it means |
|---|---|
| `--role github:you/role@<sha>`, `--role https://…@<sha>` | a pinned commit in a git repository |
| `--role ./my-role`, `--role /abs/path` | that directory, right there |
| `--role alphaca` | a role installed under `~/.config/wormhole/roles/` |

A transport is checked first, because every remote form also contains a
`/` and the path rule would otherwise swallow it. Anything with no
transport and a `/` is a path; anything else is an installed name.

An explicit `--role` beats the workspace's own `wormhole.toml`: the flag
is you speaking, the file is a default.

## From a git repository

```sh
wormhole role add github:you/your-role@<40 hex characters>
```

wormhole fetches that commit, shows you everything the role asks for, and
asks before anything is kept. Then it is a role like any other — the same
name, the same panel entry, the same `--role`:

```sh
wormhole box --role your-role
```

The name defaults to the repository's; `--as <name>` overrides it:

```sh
wormhole role add github:you/wormhole-role-java@<sha> --as java
```

To move a role to a newer commit, run `role add` again with the new sha.
wormhole prints the old commit and the new one, shows the fresh recipe,
and asks again — a re-pin is where a role's grants and build shell can
change under a name you already trust.

To remove one, delete its directory:

```sh
rm -r ~/.config/wormhole/roles/your-role
```

### The commit is the pin, and there is no other kind

A ref with no `@<sha>` is refused where you type it. `git` verifies every
object it receives against its own hash, so the commit id is the proof —
nothing about the transport is trusted, and the same forty characters mean
the same bytes forever.

| Form | |
|---|---|
| `github:owner/repo@<sha>` | shorthand for the `https://` form |
| `https://host/owner/repo@<sha>` | |
| `git@host:owner/repo@<sha>`, `ssh://…@<sha>` | over SSH |
| `file:///path/to/repo@<sha>` | a repository on this machine |

wormhole runs `git` and asks for no credentials of its own, so a **private**
repository needs a form your `git` can already authenticate — usually
`git@host:owner/repo`, since `github:` expands to `https://` and a plain
https fetch of a private repository has nothing to authenticate with.

### What you are approving

A role's `[image] build` is arbitrary shell that runs on your machine when
its image is built. Before anything is kept, wormhole shows you the whole
recipe — grants, CA trust, DNS, environment, hooks, the base tarball and
its digest, the package list, and every build line — and waits.

Approval is per commit, and host-wide. Approve `you/role@<sha>` once and it
is approved in every workspace on this machine, because a commit names the
same bytes wherever it is used. A different commit is a different pin with
no approval at all.

**What approval does not bound:** nothing limits what a role may ask for.
A role that asks for `~` gets your whole home, read-write, if you approve
it. The preview is what stands there — read it. See
[what the box can reach](guide-access).

### Where it lands, and what a launch will not do

The pointer — the URL and the commit — is written to
`~/.config/wormhole/roles/<name>/source.toml`, which is small enough to
read and diff. The fetched commit itself goes under
`~/.local/share/wormhole/checkouts/<sha>`, beside the images and bases it
is exactly like: named by a digest, never modified, shared by every role
pinned to it.

**A launch never fetches and never asks.** If the checkout or the approval
is missing, `wormhole box --role <name>` refuses and names the `role add`
that fixes it. That is what lets a role from a repository be used from a
script or a scheduled run: by the time anything launches, the network and
the human decision are already behind it.

The one exception is a ref typed straight at `--role`, with no install:

```sh
wormhole box --role github:you/role@<sha>
```

That is a person present at a terminal, so it fetches and asks. With no
terminal on stdin it refuses like everything else — a question nobody can
see is never treated as answered.

## From a folder on this machine

**Straight from the directory, nothing installed.** Any argument with a `/`
and no transport in front of it is the role's directory itself. This is
how you try one out, and how you work on one you are writing:

```sh
wormhole box --role ./roles/alphaca
wormhole box --role ~/work/my-role
```

Edits to that directory take effect on the next start — there is no copy
and no cache of the files, so the directory is always what runs.

**Installed by name.** Give it a name by putting it under
`~/.config/wormhole/roles/`. A symlink is usually what you want, because
the role stays where you edit it:

```sh
mkdir -p ~/.config/wormhole/roles
ln -s "$(pwd)/roles/alphaca" ~/.config/wormhole/roles/alphaca

wormhole box --role alphaca
```

Copying the directory there instead works too; the only difference is
whether editing the original still changes the role.

Either way, the first start builds the role's image. `wormhole build
--role alphaca` does the same thing ahead of time, if you would rather
wait for it then than at the start of a session.

An installed role shows up in the panel (`wormhole`, then `n`) alongside
the workspace's own manifest, with the full permission preview before
anything starts. A `--role ./path` does not — it was never installed, and
nothing knows to look there.

A role is also part of a box's identity. A bare `wormhole box --role X`
resumes a box that was started from role `X` and never one from another
role: a box's home carries that role's toolchain and persona, so resuming
across roles would be the wrong home wearing the name of continuity. See
[boxes](guide-boxes).

## How a role's files reach the box

The role directory itself is never mounted into the box. Its two files
travel by seeding into the box's kept home before start:

- `[agent] instructions` is composed after the built-in instructions into
  the agent's instructions file
- `[agent] preflight` is copied to `.wormhole/preflight` in the box home
  and run from there, fresh on every start — and removed when the manifest
  stops naming one, so nothing stale survives a recipe change

A hook the manifest names but the role does not carry stops the launch on
the host, with the path in the error.

## Writing a shareable role

Keep host specifics out. The tools that make that possible:

- `~` in `[access] grants` expands to whoever's home is running it
- `[access] host_ca = true` instead of granting a CA bundle path —
  wormhole finds the host's bundle wherever its distro keeps it
- install binaries into the image from pinned release URLs with a sha256
  check in `[image] build`, rather than compiling against whatever the host
  or network provides
- `default`-style env for the user's own keys; `fixed`-style only for
  paths inside the box

What a shared role still means on someone else's machine: every grant and
trust in it is granted from *their* host, to a box running on *their*
machine. The [access model](guide-access) explains what each grant carries.

To publish one, put the role at the repository root — `wormhole.toml`
beside `ROLE.md` and `hooks/` — and tell people the commit. A repository
with no `wormhole.toml` at its root is refused at the fetch, so a role in a
subdirectory is not installable; give it a repository of its own.
