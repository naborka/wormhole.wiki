# Boxes

A box is not a process. It is a kept thing with a name: its own `$HOME`,
its own history, its own logins and whatever its preflight hook installed.
Starting it runs it; stopping it puts it down; starting it again picks it
up where it was.

A folder holds as many boxes as you make.

```sh
wormhole box                 # first time here: makes a box
wormhole box                 # later: back to that same box
wormhole box --new           # another box, its own home, beside the first
wormhole ps --all            # every box this host keeps
wormhole box --id a3f9c1e40b2d   # that exact box, whenever
```

## Ids

Every box has a twelve-character id, assigned when it is made and fixed
for as long as it exists. It is the one name wormhole uses: `ps` prints
it, `attach` takes it, `--id` takes it.

```
$ wormhole ps --all
ID            NAME     STATE         ROLE     AGENT   LAST USED  WORKSPACE
a3f9c1e40b2d  Alphaca  running 8213  alphaca  claude  2m         /home/me/proj
7d2e04ab91ff  Alphaca  idle          alphaca  claude  3h12m      /home/me/proj
c518bb0d7a34  -        idle          -        claude  2d1h       /home/me/notes
```

## What a bare `wormhole box` does

It resumes this workspace's most recently used box for this role. If every
one of them is already running, it makes another.

So typing the same command twice gets you back the same box, and you never
pile up strangers by accident. Making another is something you ask for.

```sh
$ wormhole box              # box: a3f9c1e40b2d (new)
$ wormhole box              # box: a3f9c1e40b2d (resumed)
$ wormhole box --new        # box: 7d2e04ab91ff (new)
```

The role is part of the match. A box's home carries that role's toolchain
and persona, so an `alphaca-java` run never resumes an `alphaca` box —
that would be the wrong home wearing the name of continuity.

## What each box keeps to itself

| Per box | Where |
|---|---|
| `$HOME` — history, logins, toolchain, caches | `~/.local/share/wormhole/homes/<workspace>-<id>/` |
| Its claim, so the same box cannot start twice | `~/.local/share/wormhole/locks/<workspace>-<id>.lock` |
| Its snapshot, and the receipt measured against it | `~/.local/share/wormhole/snapshots/<workspace>-<id>/` |

Two boxes never share any of those. One shared `$HOME` would be two agents
writing one history, one config and one instructions file at the same time;
one shared snapshot would have each box's receipt report the other's edits.

The image is shared, because it is read-only in effect: a box gets a
throwaway copy and deletes it on exit.

## What they do share: the workspace

Boxes in one folder edit the same files, with no coordination between
them. That is the point — two agents working the same tree, like two
people would. It is also the cost, and it is worth knowing exactly where
it bites:

- **Uncommitted edits.** Last write wins, silently. Neither agent can see
  that the other overwrote it.
- **The git index.** `.git/index` is shared. Past the `index.lock`
  collisions, one agent's `git commit -a` sweeps in the other's
  half-finished files and commits them.
- **Build directories.** `target/`, `build/` and the like are fine: cargo
  and gradle take file locks, so builds queue instead of corrupting each
  other. Slower, not broken.

If you want the parallelism without the sharing, give each box its own
clone — the same thing [groups](guide-groups) require:

```sh
git clone git@github.com:you/proj.git ~/work/proj-b
cd ~/work/proj-b && wormhole box
```

A `git worktree` will not do. Its `.git` is a line of text pointing back
into the main checkout, and the box sees only the workspace you started
it in — so inside, every git command answers `fatal: not a git
repository`. A clone carries its own `.git` and works.

## Only starting the same box twice is refused

```
$ wormhole box --id a3f9c1e40b2d
wormhole: box a3f9c1e40b2d is already running (pid 8213)
```

The claim is an `flock`, held by the kernel for the process's whole life.
Nothing has to be reaped: a box killed at any point stops holding it that
instant. Whether a box is free is asked by *taking* its lock, never by
reading a list, so the answer cannot go stale between the reading and the
start.

To get a second terminal into a box that is already running, attach to it
rather than starting it again:

```sh
wormhole attach a3f9c1e40b2d          # its agent
wormhole attach a3f9c1e40b2d -- sh    # a shell beside it
```

## From the panel

```sh
wormhole
```

The panel lists every box, running and idle, most recently used first.
Enter does the one thing that row allows — join a box that is running,
start one that is not. `n` makes another box here, `d` stops a running
one, `q` quits.

Resuming from the panel starts the box in **its own** workspace, not
wherever the panel was opened.

A home the panel cannot read is named under `could not read:`, on the
panel's own screen — nothing prints over the box list while the panel is
up. Such a home is a box nothing can list or resume; `wormhole gc` reports
what it is holding.

## Upgrading

Homes kept before boxes had ids are adopted, not orphaned: an old home is
already named `<workspace>-<twelve hex>`, and that hex is read as the id
of its workspace's first box. History, logins and installed toolchains
carry over with nothing to do.

## Reclaiming

`wormhole gc` reads each home's own record to decide. A home whose
workspace no longer exists is proven dead and can go; one whose workspace
is still there is kept, however long it has been idle.

```sh
wormhole gc              # report only
wormhole gc --delete     # remove what is proven dead
```

A box you are finished with is removed by removing its home. There is no
`wormhole rm` yet, and inventing one that guesses would be worse than
saying so.
