# The words this project uses

One name per thing, and the names it deliberately avoids. Worth reading
before the guide: the documents, the code and the error messages all use
these words in exactly this sense, so "box", "role" and "grant" are never
loose synonyms for something else.

Rendered unchanged from
[`CONTEXT.md`](https://github.com/naborka/wormhole/blob/dev/CONTEXT.md)
at the repository root.

---

# wormhole

Isolation tool for AI coding agents run with all permissions granted. The agent is assumed hostile: it sees one directory and nothing else of the machine, holds no credential you did not grant, and reaches no host you did not name.

## Language

One name per thing, and the names this project avoids. The documents, the code and the error messages all use these words in exactly this sense.

### Core nouns

**Workspace**:
The directory wormhole was invoked in, identified by its absolute path. The only host directory a box writes.
_Avoid_: project, repo, working directory

**Manifest**:
The `wormhole.toml` that is the whole recipe for a box — image, agent, access, environment. A workspace has one; so does a role.
_Avoid_: config, settings, profile

**Box**:
The running sandbox for one workspace. Its root filesystem is a throwaway copy of the image, deleted when the box exits. A workspace holds as many boxes as you make, each with its own id and its own home.
_Avoid_: container, sandbox, VM

**Session**:
One terminal attached to a box. The launch holds the first; `wormhole attach` opens more.
_Avoid_: tab, instance, agent run

**Role**:
A directory holding a manifest and whatever that manifest names — an instructions file, a preflight hook — that is not tied to one workspace. Reached by path, by installed name, or by pinned commit; those are three ways to *reach* one role, never three roles.
_Avoid_: profile, template, persona (a persona is a file a role ships, not the role)

**Source**:
Where a role comes from, and therefore which role it is: the canonical directory of one on this machine, the repository URL of one that was fetched. What a box records, and what decides whether two starts mean one box. Not the commit — that is which *version* — and not the name, which is one of several spellings.
_Avoid_: origin, identity, ref (a ref is what the user types)

**Boundary**:
The namespaces a box runs behind: user, mount, UTS and PID always, plus a network namespace with no route out of the machine when `network = "none"`. No daemon, no root, no Docker.
_Avoid_: jail, isolation level

### Images

**Base**:
The rootfs tarball a manifest names by URL, verified against `base_sha256` before anything is extracted. Cached under its digest and shared by every image built from it.
_Avoid_: distro, rootfs image

**Image**:
The finished read-only tree — base, packages, build lines — cached under a digest of `[image]`. Change a key in that table and the next build builds; change one anywhere else and it does not.
_Avoid_: layer, snapshot, container image

**Home**:
The per-box directory mounted as the box's `$HOME`. The only box state that outlives the box: logins, history, and whatever the agent installed there.
_Avoid_: home volume, state dir

### What a box can reach

**Grant**:
A host path that a manifest's `[access] grants` names, mounted into the box. Baseline is empty — the workspace and nothing else — and every grant prints at launch.
_Avoid_: permission, allow rule, exception

**Broker**:
The host-side process that holds the credential and hands the box a socket instead, so the box needs no key of its own.
_Avoid_: proxy (say which: reverse proxy or CONNECT proxy), gateway

**Credential**:
A secret that belongs to the host. Either granted as a file the box may read, or held by the broker and never entering the box at all.
_Avoid_: token, key, secret (except when quoting a protocol field)

### A role from a repository

**Pin**:
The commit a remote role is installed at. `git` verifies every object against its own hash, so the commit id is the proof and nothing about the transport is trusted. A ref with no pin is refused where it is typed.
_Avoid_: version, tag, revision

**Checkout**:
The fetched commit on disk, under `checkouts/<sha>` in the data home. Named by a digest, never modified, shared by every role pinned to it.
_Avoid_: clone, cache

**Approval**:
The yes given at `wormhole role add`, after the whole recipe has been shown. Per commit and host-wide: a different commit is a different pin with no approval at all. A launch never asks — it refuses and names the `role add` that fixes it.
_Avoid_: trust, consent, permission

### Safety

**Launch assertion**:
A check run before the terminal is handed over. Failure is refusal to start, never a warning and never a quiet downgrade.
_Avoid_: health check, precondition warning

**Banner**:
What every start prints about the box it is starting — boundary, network, grants, image. What makes a staged boundary honest.
_Avoid_: status line, header

**Receipt**:
What the agent changed in your workspace, measured on the way out against a snapshot taken before the start. A fact rather than a promise.
_Avoid_: diff, summary, report

**Panel**:
The box list reached by running `wormhole` with no arguments. Starts, joins and stops boxes, and shows the full permission preview before anything starts.
_Avoid_: TUI (that is the whole terminal program), dashboard, control panel
