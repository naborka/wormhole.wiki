# Roles

A role is a box recipe that is not tied to one workspace: a directory
holding a `wormhole.toml`, plus whatever that manifest names — an
instructions file, a preflight hook. Point wormhole at it from any
workspace.

```
roles/alphaca/
  wormhole.toml       # the recipe: image, agent, access, env
  ROLE.md             # persona, named by `[agent] instructions`
  hooks/preflight.sh  # runtime setup, named by `[agent] preflight`
```

## Shipped roles

Two, both the same persona, differing only in the toolchain their image
carries:

| Role | For |
|---|---|
| `alphaca` | Rust — `cargo`, `rust-analyzer` |
| `alphaca-java` | Java and Kotlin — JDK 21 and 17, Gradle, Maven, Eclipse JDT.LS |

The persona text is duplicated between them because a manifest names one
instructions file and there is no way to compose two. Edit one, edit both.

## Using a role

By installed name — a directory (or symlink) under
`~/.config/wormhole/roles/`:

```sh
ln -s "$(pwd)/roles/alphaca" ~/.config/wormhole/roles/alphaca
wormhole box   --role alphaca
```

The first start builds the role's image; `wormhole build --role alphaca`
does the same thing ahead of time if you would rather wait for it then.

Or by path, no install needed — any argument with a `/` is the role's
directory itself:

```sh
wormhole box --role ./roles/alphaca
```

An explicit `--role` beats the workspace's own `wormhole.toml`: the flag
is you speaking, the file is a default. Without `--role`, the workspace
manifest is used.

The panel (`wormhole`, then `n`) lists the workspace manifest and every
installed role, and shows the full permission preview before starting —
grants, CA trust, DNS, environment, hooks, image state.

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
