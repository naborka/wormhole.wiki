# Plan

The build order and its tests, rendered unchanged from
[`PLAN.md`](https://github.com/naborka/wormhole/blob/dev/PLAN.md)
at the repository root.

---

# wormhole — MVP plan

Companion to `CONCEPT.md`. That document says *what* and *why*; this one says *in what order*, and where to stop and start using it.

Every step below names its failing test first. No production code without a test that demanded it.

---

## Crate layout

Two crates. The only boundary the compiler must enforce is purity, and that needs one crate split, not six.

| Crate | Owns | Touches the OS? |
|---|---|---|
| `wormhole-core` | the five port traits, their in-memory fakes, mount planning, role manifest, grants, egress policy, launch assertions as data, banner rendering | **no** — pure, no syscalls, no I/O |
| `wormhole` | CLI, TUI, wiring, and every port impl as a module: `boundary.rs` (`clone`/`unshare`/`pivot_root`/`mount`/seccomp/Landlock), `rootfs.rs` (registry pull, layer cache, overlay), `broker.rs` (reverse proxies, credential injection, OAuth refresh, streaming relay), `term.rs` (PTY master, raw mode, VT screen model), `path.rs` (canonicalisation, symlink resolution) | yes |

Five ports, each defined in `wormhole-core` with an in-memory fake: `Boundary`, `RootFs`, `Broker`, `Terminal`, `PathResolver`. Every decision in the system is reachable through them without a kernel. Ports are traits, not crates — a module graduates to its own crate only when compile time or reuse demands it, which is a mechanical extraction later, not a design decision now.

**Purity is enforced mechanically:** `wormhole-core`'s `Cargo.toml` carries no `libc`, `nix`, or `tokio` dependency, and a one-line CI check keeps it that way.

**Rule that keeps this honest:** if a test needs a real kernel, the logic under test is in the wrong crate. Move the decision into `wormhole-core` and leave only the syscall in the impl module.

**`PathResolver` exists because the purity claim was false without it.** Validating a grant means canonicalising it and resolving symlinks — that is I/O. So `MountPlan::compute` takes *already-resolved* paths and never touches the filesystem; resolution happens behind the port, and its fake lets a test declare "this path is a symlink to `/etc`" without creating one. Without this split, the very first grant-escape test would need a real filesystem and `wormhole-core` would not be pure.

---

## Step 0 — `wormhole doctor`

**Start here.** No ports needed, immediately runnable, and it closes two open assumptions before any architecture is committed.

Probes, each with its own specific failure message:

- `unshare(CLONE_NEWUSER)` succeeds unprivileged
- `/proc/sys/user/max_user_namespaces` > 0
- `/etc/subuid` and `/etc/subgid` have a range for your user
- Landlock ABI version available
- unprivileged `overlayfs` mount works, else `fuse-overlayfs` present
- cgroup v2 delegation available for resource limits
- workspace filesystem supports reflink (records stage-2 snapshot feasibility)
- `/dev/kvm` and `/dev/vhost-vsock` present — **records `MicroVM` readiness, assumption #6**
- the uid-map overlap probe from **assumption #1**, run as a diagnostic rather than asserted

**Tests (pure):** table-driven — a set of fake probe results maps to an expected verdict, exit code, and message set. The probe *execution* is a thin trait; the *verdict* is pure and is what the tests cover.

**Why first:** if userns is restricted on this host, everything after Step 3 is wasted. Find out in an hour, not a fortnight.

---

## Step 1 — mount plan (pure, no kernel)

```rust
MountPlan::compute(workspace: &Path, home: &Path, layers: &[Layer], grants: &[Grant])
    -> Result<Vec<MountOp>, PlanError>
```

This is where default-deny lives. It is pure, so it can be tested exhaustively.

**Tests:**
- workspace appears exactly once, rw, at its **host-identical** path
- no host path other than the workspace and explicit grants appears anywhere in the plan
- `/etc/resolv.conf` is never in the plan — asserted, not assumed
- `/etc/hosts` is synthetic: `127.0.0.1 localhost` plus the box's own hostname. The hostname entry is not cosmetic — Node and JVM startup paths call `gethostbyname(hostname)` and hang or fail without it
- `/etc/passwd`, `/etc/group` synthetic, your user only
- ordering is valid: parents mounted before children, overlay before binds into it
- a grant containing `..`, a grant that is a symlink (any symlink — the refusal names the target so the user grants the real path), or a path overlapping the workspace is **rejected**
- nested and duplicate grants normalize to one mount
- grants default to `ro`; `:rw` is explicit
- property test: for any generated grant set, no planned source path lies outside `workspace ∪ grants`

---

## Step 2 — launch assertions and banner, as pure data

Every assertion from CONCEPT.md §8 exists first as a pure verdict: probe results in, refusal-or-proceed out. The banner renders from the same data. Pulling this ahead of the first real box costs nothing — it is data — and means the ratchet exists before there is anything to regress.

**Tests (pure):**
- each of: digest mismatch · a readable credential path · a reachable route · an unplanned rw host mount · a retained capability · a held lockfile → maps to refusal with its own distinct error
- the banner renders the live boundary, egress set, and grant count, from data — pure function, snapshot-tested

Step 6 wires these verdicts to real probes; nothing about the decisions changes there.

---

## Step 3 — `Boundary` port + `Namespaces` impl

First real box. Run `/bin/true`, then `/bin/sh -c 'ls -a /'`.

**Integration tests (real kernel, gated by a feature flag so unit tests stay fast):**
- the visible filesystem equals the plan from Step 1 — nothing more
- a file created inside the workspace lands on the host owned by **your** uid, at the host-identical path
- `connect()` to any external address fails; no default route exists
- capability bounding set is empty of `CAP_SYS_RAWIO`, `CAP_SYS_BOOT`, `CAP_SYS_MODULE` and cannot be reacquired
- `/proc` inside shows only processes from this box
- child exit status propagates
- the supervisor creates a **second** namespace set as a sibling, not nested (the §4 shape, verified now while it is cheap)

---

## Step 4 — `RootFs` port + digest-pinned base

`debian:13-slim` by digest → `layers/base-<digest>/`.

**Tests:**
- manifest digest and every layer digest verified before unpack
- a mismatched digest **refuses**, leaves no partial layer behind
- an interrupted download leaves no half-unpacked layer
- a cached layer is reused with the network unreachable
- unpack rejects entries with absolute paths, `..`, or symlinks escaping the layer root

**Decided: own the registry client, ~300 lines.** The "nothing for you to install" claim in CONCEPT.md §12 is load-bearing and an external `skopeo` would contradict it. Manifest fetch, layer fetch, digest verification, tar unpack with path validation. Behind the `RootFs` port either way.

---

## Step 5 — assemble the box

overlay(base) + workspace + `$HOME` + tmpfs + synthetic `/etc`. Run `bash -c 'echo hi'`.

**Tests:**
- overlay lowers stack in declared order; the **run-time** upper is a tmpfs and vanishes on shutdown (distinct from the **build-time** upper, which Step 11 freezes into a role layer)
- `$HOME` content survives two consecutive boots
- `wormhole reset` discards `$HOME` and nothing else
- the lockfile prevents the same box being started twice into one `$HOME`, and lives host-side under `~/.local/share/wormhole`, never inside the box
- cgroup v2 limits are applied — cpu, memory, pids. **CONCEPT.md §10 claims runaway resource use is "enforced"; without this step that claim is false**, and a doc asserting a protection the code does not implement is worse than no claim

---

## Step 6 — wire the launch assertions

The pure verdicts from Step 2 get real probes. Refusal, not a warning; each violation already has its distinct error from Step 2.

**Tests (integration):**
- each Step 2 verdict fires from a real violated precondition
- the banner is emitted on **every** launch, including `--role` and non-interactive paths
- launch refusals print to stderr before any PTY exists — no panel is needed for them, by construction

This step is the ratchet. Nothing after it can quietly regress an invariant.

---

## Step 7 — PTY passthrough, foreground

`wormhole -- bash` gives you an interactive shell in the box.

**First moment you can feel the thing.**

**Tests (`Terminal` fake, no real tty):**
- bytes flow both directions; nothing is dropped or reordered
- raw mode is restored on normal exit, on error, and on panic
- window size changes propagate to the PTY
- child exit code becomes the process exit code

---

## Step 8 — broker: model API

Host-side reverse proxy, unix socket into the box, ~100-line in-box forwarder on `127.0.0.1`. Shape already proven by CONCEPT.md spike #14.

Broker errors surface to the agent as HTTP responses in its own TUI — nothing here waits on the control panel.

**Tests, all against a fake upstream:**
- the dummy `x-api-key` is stripped and never forwarded
- the real credential is injected; **no log line, error, or panic message ever contains it**
- the response is **streamed** — assert the client receives the first chunk before the fake upstream has finished writing. This is the test that stops a buffering implementation from shipping
- refresh is **proactive**: when `expiresAt` is within a margin, the broker refreshes *before* forwarding, rather than waiting for a 401
- reactive refresh-on-401 exists as a fallback and is attempted **only before the first response byte is flushed**. Once headers are on the wire a retry is impossible, so a mid-stream auth failure surfaces to the agent — asserted as the documented behaviour, not left to chance
- a refresh failure produces a specific, actionable error rather than a blanket 401 — the agent retries ~7× on 401 and would otherwise burn all of them silently
- the credential file is re-read per request, so a rotation outside the process is picked up
- from inside the box: the broker socket is reachable and nothing else is

**Rotation is the hard part, and it is proven, not assumed** (CONCEPT.md spike #15). Tests for it:

- refresh takes an exclusive `flock` on the credential file, re-reads **under the lock**, and skips the refresh if another writer already renewed it
- the write-back is atomic: temp file, `chmod 600`, `rename`. A killed process never leaves a torn credential
- two brokers started concurrently produce **one** refresh, not two — the second observes the first's result. This is the test that stops a silent re-login bug that would otherwise appear only on a second workspace, hours in
- a rotated refresh token is persisted before the response is served, so a crash after refresh does not lose the new token

---

## Step 9 — agent layer

`wormhole agent install claude[@version]` — throwaway box, build-time allowlist, npm install, freeze read-only layer keyed by version.

**Tests:**
- the layer is read-only and shared across two different workspaces
- the same version resolves to the same cached layer without network
- the **build** box has exactly the build allowlist; the **working** box has none of it
- nothing installs at box start — there is no runtime hook, by design

---

## Step 10 — run the agent

`wormhole` boots a box and runs Claude Code against the broker.

### ← FIRST RUNNABLE. Dogfood to answer assumptions, not to switch.

At this point: your project directory and nothing else of your machine, no credential in the box, no route but the broker, boundary printed on every launch. **No persona yet** — which means this is worse than the role container you use today, and you will not actually switch here. That is Step 11. Saying otherwise would be optimism dressed as a milestone.

Run it anyway, because these questions decide the rest of the design and only a real run answers them:
- does the absence of DNS break anything you did not predict (assumption #3) — **measure startup time**; Claude Code does update and feature-flag checks (`cachedGrowthBookFeatures` is in `account.json`) and with no route those must fail *fast*, not hang
- does `debian:13-slim` + npm-installed Claude actually run (assumption #4)
- how badly do you miss `apt-get install` inside a running box — that is the signal for whether the `CONNECT` proxy is MVP-1 or urgent
- how badly do you miss the claude.ai connectors that the dummy key disables

---

## Step 11 — roles, from a local directory

`--role ~/.config/wormhole/roles/chief`. Manifest parse, `files` materialisation, `setup` layer.

**Tests:**
- strict parse: an unknown field is an **error**, not ignored
- `version` is required; a newer version than this binary understands is refused
- `mode = "overwrite"` re-materialises on every boot, **verified after mounts are in place, both under `$HOME` and under the workspace** — this is the assertion that would have caught spike #12 on day one
- `mode = "seed"` does not clobber an existing file
- a `dst` escaping the box is rejected
- `src` outside `files/` still ships (the `shared/persona.md` case)
- a role layer rebuild is byte-identical
- a role `egress` request beyond the configured ceiling is refused, with a diff — printed at launch, before the PTY; the panel is not required for this refusal to be visible

### ← Roles done. MVP-0 completes at Step 14.

Your persona, your settings, your skills, boxed. Steps 12, 13 and 14 finish it: the control panel, the `CONNECT` proxy (without which `apt-get`, WebFetch and context7 stay dead), and read-only git plus GitHub API. From Step 11 on it is already better than the role container you use today — same persona, but no credential inside it and no host path but the project.

---

## Step 12 — control panel

Deferred to here deliberately. Nothing earlier needed it: launch refusals print to stderr before the PTY exists (Step 6), broker errors reach the agent as HTTP responses (Step 8). The first thing that genuinely needs a live prompt is the blocked-host flow of Step 13 — so the panel arrives exactly one step before its first real customer, instead of before the first runnable.

VT screen model, `Ctrl-\` toggle, grants list, credential revocation, egress grants.

**No live mount injection.** Mount grants are launch-time only; granting a path means restarting the box. Boots are instant (layers cached), mount revocation was never retroactive anyway (CONCEPT.md §5 — open fds survive `umount`), so a restart is what honest revocation already required. This deletes the only `setns` code in the MVP. Live injection is post-MVP if dogfooding demands it.

**Tests:**
- recorded byte streams → screen model → `contents_formatted()` restores an identical screen (fixture-driven, no tty)
- toggling in and back leaves the agent's screen byte-identical
- the panel renders from core state only; it holds no decision of its own
- revoking a credential is **retroactive** — the very next request fails
- the panel lists mount grants and offers no revoke; it says a mount change means restart, rather than implying a live revoke exists
- the panel says **"revoked in this box"**, never "revoked" — one broker per box, so it cannot speak for another (CONCEPT.md §10, risk 7)
- a role's `egress` request renders as a diff and is refused until approved — **including local roles**, so the approval path is exercised daily rather than first meeting reality when git-sourced roles land

---

## Step 13 — `CONNECT` proxy

Baseline allowlist is **empty**. Every host comes from a role request or a panel grant.

**Tests:**
- exact-name match; one-level wildcard `*.crates.io` matches `static.crates.io` and **not** `a.b.crates.io`
- **`*.X` is rejected unless `X` is itself allowed** — so `*.github.io` cannot be granted without `github.io` as a target in its own right. No Public Suffix List, one rule, exhaustive table test
- an IP literal in `CONNECT` is refused — allowlists are names
- the enumerated GitHub set is reachable: `github.com`, `codeload.github.com`, `raw.githubusercontent.com`, `objects.githubusercontent.com`
- **`api.github.com` and `gist.github.com` are refused** — the API's only path is the broker, and a wildcard must never be able to grant them
- a blocked host produces a refusal plus a panel prompt, never a hang; one keystroke grants it and the pending request proceeds

---

## Step 14 — git and GitHub API broker, read only

`insteadOf` rewrite in a box-local gitconfig, token injected host-side, scoped to this workspace's remotes.

**Tests:**
- clone and fetch of a workspace remote succeed; any other repo is refused
- **push is refused** — no push path exists
- GitHub API `GET` succeeds through the broker; **`POST`, `PATCH`, `PUT`, `DELETE` are refused**
- specifically refused, because each one reinstates push by another route: `PUT /repos/*/contents/*`, `POST /repos/*/git/refs`, `POST /gists`
- the host's `.git/config` and `~/.gitconfig` are never modified
- the token never appears inside the box, in any log, or in any error message

---

## After MVP-0 — ordered by what the dogfooding tells you

| Candidate | Unblocks |
|---|---|
| Live mount injection via `setns` | granting a path without restarting the box — only if restart friction proves real |
| Git-sourced roles, SHA-pinned, with an update diff | sharing a role; supply-chain story |
| N sessions with per-session PID/mount/net namespaces | the multi-agent goal (§4) |
| Reflink checkpoint and restore | undo for `rm -rf`, without giving up transparency |
| `MicroVM` boundary | the host-kernel row of the §1 table — blocked on `/dev/kvm` and libkrun #329 |
| Crate extraction (`boundary`, `rootfs`, `broker`, `term` out of the binary crate) | compile time or reuse, if either ever hurts — mechanical, no design change |
| Box groups — the hole manager | several boxes cooperating through a shared directory; see §"Box groups" below |

---

## Spikes to run in parallel, independent of the steps

Each is cheap and each removes a decision from the critical path.

**Done:** broker-side OAuth refresh — proven live, CONCEPT.md spike #15. It rotated the refresh token, which is what put `flock` and atomic write-back into Step 8.

Remaining:

1. **Assumption #1** — the uid-map overlap test. One `sudo` command. Decides whether §4's namespace separation has an alternative.
2. **Assumption #7** — `vt100` upstream health. Check maintenance, compare `vt100-ctt` and `vt100-psmux`, decide vendor-or-depend before Step 12.
3. **Assumption #4** — `debian:13-slim` + npm Claude Code. A `docker run` and an `npm i -g` proves or kills it in ten minutes.
4. **Assumption #9** — is `anthropic-beta: oauth-2025-04-20` required? Isolate it so the header set is understood rather than copied.
5. **Assumption #10** — does `gh` accept a base-URL override cleanly? Decides whether the GitHub API broker is usable through `gh` or only through `curl`.

---

## One decision still open

**Agent separation mechanism.** §4 recommends namespace-per-session; assumption #1 may reopen uid-per-agent. Not needed until N sessions land, and Step 3 already verifies sibling-namespace creation, so the shape is proven early and cheaply either way.

---

## Box groups — the hole manager

Several boxes, each its own role, model and workspace, cooperating through files.
The canonical trio: a lead on a top model running an endless plan-and-delegate
loop, a heavy implementer on Opus, a cheap model for small tasks. The first
slice is Claude Code only — members differ by model in their role manifests,
never by binary. The protocol itself is plain files and never knows which
binary sits behind an inbox (CONCEPT.md §7's transport-not-abstraction rule
applied once more), so other agent CLIs are a later role, not a redesign.

### What was rejected, and why

- **A shared free-text chat file.** Multiple writers interleave (`O_APPEND` is
  atomic per write, not across large concurrent writes), polling burns tokens,
  free text loses task state, and two polite agents thank each other forever.
  Every surveyed orchestrator that started here migrated to a task board with
  per-agent mailboxes.
- **Keystroke injection into an idle interactive TUI** (the tmux `send-keys`
  school). Documented at 70–80% delivery, clobbers messages mid-thought. Dead
  end; the fix is to invert it — idle means *no agent process exists*, and
  waking means *spawning one*.
- **Claude Code's native agent teams** as the foundation. It proves the design
  (mailbox files, task list, flock claiming) but sits behind an experimental
  flag, churns between versions, and binds the group to one agent binary.
  Revisit when it stabilises; the hall layout below deliberately mirrors it so
  a later migration is a remount, not a redesign.

### The hall

One directory per group on the host, `~/.local/share/wormhole/groups/<name>/`,
bind-mounted rw into every member box at a fixed box path. Everything inode-based
survives bind mounts across mount namespaces on one host: `rename(2)` atomicity,
`flock`, and inotify all work, which is the entire kernel surface the protocol
needs.

```
groups/<name>/
  group.toml            # members: name, role, workspace
  tasks.jsonl           # the board: id, owner, status, deps, spec, result — lead is the sole writer
  inbox/<member>/tmp/   # writers compose here…
  inbox/<member>/new/   # …then rename(2) in: atomic, lock-free, one file per message
  inbox/<member>/done/  # the wrapper moves consumed messages here
  results/<task>.md     # cold handoffs: full spec in, full report out — never a transcript
```

Rules the protocol stands on, each one a documented failure when violated:
single writer per file (the board is the lead's; a message file has one author);
structured task records, never free-text state; cold handoffs (a worker gets a
spec file, not history); disjoint workspaces per member (`group::parse`
already refuses a shared one, because two agents editing one tree lose
each other's work); message volume capped by the turn-based baton, not by
throttling.

### Waking: the wrapper loop

A member box's main process is a seeded wrapper, not the agent:

```sh
while true; do
  [ -n "$(ls "$HALL/inbox/$ME/new")" ] || inotifywait -qq -e moved_to "$HALL/inbox/$ME/new"
  msg=$(oldest file in new/)
  <agent headless invocation> "$(cat "$msg")"
  mv "$msg" "$HALL/inbox/$ME/done/"
done
```

The check-before-block line is load-bearing: a message that arrives while the
agent is mid-turn fires an event nobody is listening for, and without the check
the wrapper would sleep on a non-empty inbox.

The headless line comes from the role, because it is agent-specific. In the
first slice both lines are Claude Code: `claude -p "<msg>" --resume <sid>` for
the lead (it must remember its plan; capture `session_id` from
`--output-format json` on the first turn), plain `claude -p "<msg>"` for a
stateless worker — every task is a cold handoff, so it needs no session at
all, and its model comes from the role manifest's `[agent] model`. Idle costs
nothing: no process, no polling, no tokens.

Who wakes whom: the sender does, by renaming a message into the recipient's
`new/`. That one `rename` is simultaneously the message, the wake-up, and the
baton — the group is turn-based without any scheduler.

### The sweep

The one thing agents cannot do for themselves: a worker that dies mid-task
notifies nobody, and the group sleeps forever. The supervisor (`wormhole group`,
which holds every member pid via the registry) sweeps the board on a timer: a
task `assigned` with no result past its deadline maps to a nudge (re-drop the
message) or an escalation (a message to the lead naming the stuck task). The
verdict is a pure function of the board and the clock; the timer and the file
moves are the impure shell around it.

### What G1–G3 left out, and why it blocks use

Two gaps, both found by reading the finished code rather than by running it,
and both load-bearing.

**No member is ever told the protocol.** A member box gets the hall bound at
`/hall` and a wrapper that feeds it messages, but its instructions are
wormhole's built-in `AGENT.md` plus the role's own file, and neither mentions
the hall. The agent therefore does not know the board's schema, its own member
name, who else is in the group, or where a result goes. The protocol exists as
data with no reader: the G3 kernel test passes only because its stub agents
have the protocol hard-coded in the test. A lead cannot assign work to a worker
whose name it has never seen, and a worker cannot answer an inbox whose path it
was never given.

**Nothing hands the group a task.** The only way in is a hand-made maildir
drop — write a file into `inbox/<lead>/tmp/` and `mv` it into `new/`. That is
the protocol working exactly as designed, and it is not a way for a person to
start work.

Both have the same root: the hall was built as plumbing without a contract.
Files move correctly; nobody is told what they mean. Every later protocol
artifact will repeat it unless the contract itself becomes a seeded, tested
thing.

### The roster: what a group manifest is for

A group manifest is not a second copy of a role manifest. A role already
carries the image, the packages, the model, the grants and the persona. A group
attaches roles that exist and adds only what a role cannot know: who else is in
the group, what each member is for, and how work moves between them.

```toml
version = 1
instructions = "MISSION.md"        # group-level, appended to every member

[routing]
mode = "lead"                      # or "peer"
lead = "arch"                      # required when mode = "lead"
deadline_secs = 900                # sweep default, so a hand-dropped task is covered
max_hops = 12                      # peer mode only: the loop cap

[[members]]
name = "arch"
role = "alphaca"
workspace = "~/work/main"
model = "claude-opus-5"            # optional; overrides the role's [agent] model
description = "Owns the plan. Splits work, judges results, never writes code."
```

Three additions to what G1 parses, each earning its place:

- **`description`** — what the member is good at. Without it neither a lead nor
  a peer can route: the lead has no basis to assign, and peer mode has no
  routing table at all. It is the datum that makes either mode possible.
- **`model`** — the canonical trio (top-model lead, Opus implementer, cheap
  gofer) today needs three roles with three images, because the model lives in
  the role manifest. The model reaches the box as `ANTHROPIC_MODEL` and is no
  part of the image recipe, so overriding it per member costs one environment
  entry and removes the duplicated roles.
- **`[routing]`** — mode, lead, the default deadline and the hop cap in one
  table, which also keeps `version` and `instructions` above the first table
  header where TOML requires them.

Moving `lead` under `[routing]` breaks the G1 shape. Nothing is installed
anywhere yet, so the migration cost is zero and the shape should be right
before it has users.

### Lead mode and peer mode

**Lead mode** is what G1–G3 built. The lead is the board's sole writer, the
sweep escalates to the lead, and workers are stateless. Nothing about the
protocol changes.

**Peer mode** has no lead: every member sees the roster with descriptions and
decides itself who should hold the work next. It breaks the single-writer rule
— but not the correctness that rule protects. With maildir routing **the
message is the baton**: a task sits in exactly one inbox at a time, so no two
members can claim it. What multiple writers really break is the board's
mutable rows, so in peer mode the board becomes an append-only event log — each
member appends its own `handoff` and `result` lines, and the current state is a
fold over the log rather than a row someone rewrites.

Peer mode's real failure mode is a routing loop: A forwards to B, B forwards
back to A, and the group burns tokens forever with nothing produced. Prompting
against it is not a fix. Every message carries a `hops` count; past
`max_hops` the delivery goes to `/hall/human/` instead of a member. That
directory is also where the sweep escalates when there is no lead — the honest
answer to "who does a leaderless group escalate to" is: the person who started
it.

### Steps, test-first as ever

**G1 — group manifest and hall plan (pure).** Parse `group.toml`; refuse
duplicate member names, shared workspaces, unknown roles. Hall mount ops join
each member's plan rw; the preview shows the hall like any grant.
*Tests:* validation table; the hall appears exactly once rw in each member's
plan; a member plan never contains another member's workspace; property test —
no planned source outside workspace ∪ grants ∪ hall.

**G2 — hall protocol as data (pure).** Task record serde over JSONL; message
file naming; the sweep verdict.
*Tests:* board round-trips; a corrupt line is an error naming the line, never a
panic; sweep table — fresh assigned task → nothing, overdue with no result →
nudge, overdue twice → escalate to the lead; a `done` task is never swept.

**G3 — `wormhole group` (impure shell).** Start members, seed wrappers, run the
sweep on a timer, extend `ps`/panel with the group. Kernel-gated integration
test: two real boxes, a task file dropped into the lead's inbox, assert the
worker's result file and the lead's wake — no polling loop in the test either;
watch the hall.

**G4 — the contract, and a way in and a way to look.** Three parts of one
thing: a group that a person can actually use.

1. `group.toml` gains `description` and `model` per member and a `[routing]`
   table; a group-level `instructions` file is appended to every member.
2. `HALL.md`, baked into the binary like `AGENT.md` and rendered per member —
   own name, the roster with each member's role, model and description, the
   board schema, the results path, the message recipe (compose in `tmp/`,
   `rename(2)` into `new/`), and in lead mode who assigns and who answers. It
   is appended only when the box has a hall, so a solo box never grows a
   protocol it cannot use.
3. `wormhole task <group> [--to <member>] <text>` drops a message the way the
   protocol says — default recipient the lead — and `wormhole hall <group>`
   shows the board, the per-member inbox counts and the human outbox.

*Tests:* the rendered `HALL.md` names the member itself, every other member
with its description, and no path outside the hall; a solo box's instructions
contain no hall text; `task` composes in `tmp/` and renames into `new/`, never
writes into `new/` directly; an unknown `--to` is refused naming the members
that exist; a per-member `model` overrides the role manifest's in the box
environment and leaves the image recipe digest unchanged; the `hall` view
renders a board with a corrupt line without failing, naming the line.

**G5 — peer mode.** `mode = "peer"`: no lead, an append-only board, `hops` on
every message, `max_hops` enforced by the deliverer, and `/hall/human/` as the
terminus for exhausted messages and for sweep escalations with no lead to take
them.
*Tests:* the fold over an append-only board with interleaved writers gives one
state per task; a message at `max_hops` is delivered to the human outbox and
never to a member; the sweep with no lead escalates to the human outbox; a
`handoff` event names both members, so `hall` can show who holds what.

**G7 — a group that runs itself, and a person it can ask.** Done. Three
parts of one thing, plus three bugs the first two found.

1. `[routing] tick_secs`: `hall::pulse` is a pure verdict over the board, the
   inbox counts, the open questions and the clock — Busy, Held, Early or Tick.
   The supervisor takes both verdicts from one read of the hall, sweeping
   first so a nudge it delivers counts as work in flight. The tick message
   names all three answers a lead may give and the file each is written to,
   because a tick that offered only "start something" is a machine for
   inventing work.
2. `asks/open/<id>.md` and `wormhole answer <group> <id> <text>`: a member
   writes a `from:` line and its question, and stops. Waiting is free — the
   member does not exist between turns, so no process is parked. The answer
   carries the question back, because a worker is stateless and a lead's
   session may have compacted since. An open question holds the tick and
   shelters its asker from the sweep.
3. A per-member `grants` list: the same argument as `model`, one step
   further. A mount is no part of an image recipe, so members of unequal
   power share one role and one build — which is what makes a crew where
   only the member that merges holds the credential to merge.

*Found by building it, all three the same class — two places deciding one
thing:*

- **The wrapper called a failed turn a finished one.** It read `$?` and
  nothing else, and Claude Code's headless contract prints a failure inside
  the run as the result and still exits 0. A member whose credential expired
  retired its message to `done/` and the group went quiet with the work gone.
  Now a turn must exit 0 **and** its reply must say `"subtype":"success"` —
  checked against the real CLI, 2.1.232 — and a turn that did neither keeps
  its message, retries with a growing wait, and tells the person after three.
- **A brokered member never started its forwarder.** The forwarder is started
  by `launch_command`, which a member never runs: its main process is the
  wrapper. The wrapper knew about the preflight hook and not about the
  forwarder, so every member of a brokered group was pointed at a port with
  nothing behind it. `manifest::pre_agent_script` is now the one list both
  read.
- **The sweep chased members that had stopped to ask.** Silence and waiting
  look identical from the board. It is derived from the questions, which name
  who asked, so nothing has to be written on the board for it to be true.

*Also corrected:* the documented setup for a second box on one project was
`git worktree`, which cannot work — a worktree's `.git` is a pointer into the
main checkout, which the box does not mount, so git inside it answers `fatal:
not a git repository`. Proven, then fixed in `groups.md`, `boxes.md` and the
refusal messages that suggested it.

*Tests:* the pulse table (busy on a message in hand or work assigned, held on
an open question or the lead's own "nothing left", early inside the interval,
due at once when never ticked); a standing "nothing left" goes stale the
moment work moves; the answer carries the question back; a question naming
nobody is refused by name and stays open; `hall` shows a question above the
board with the command that answers it; the wrapper keeps its message when
the turn exits badly, when it exits well and reports a failure, and when it
says nothing at all — and an agent quoting the success field in its own text
cannot talk past the check; both agent lines write where the loop reads; a
brokered member's wrapper starts the forwarder and a plain one grows nothing;
every generated wrapper parses as shell.

**G6 — every launch builds what it needs.** A missing image was a refusal
naming another command to run first, which made the person the build system.
`wormhole box` and `wormhole group` build it themselves instead; `wormhole
build` stays, as the way to pay that cost when it suits you. Building is
claimed by the digest of what is built, so two starts wanting one image queue
instead of writing into each other's `.partial` directory.
*Tests:* a box with no image builds one instead of refusing; a second build
waits for the one already running and finishes nothing while it holds the
claim; a group builds a role image nobody built, after its refusals and
before its hall.

### Named risks

- **The credential race gets worse before the broker.** N always-on boxes share
  `~/.claude/.credentials.json` rw; spike #15 proved the refresh token rotates
  and admits one writer. The baton serialises most turns, but host use races
  remain. Interim position: accepted, cost is a `/login`; the broker is the fix
  and groups pull it forward.
- **The hall is a deliberate hole between mutually-untrusted agents.** CONCEPT.md
  §4 wants boundaries between agents; the hall is a rw side-channel through
  them. Contained: it carries only protocol files, it is previewed at start,
  and a message is data, never consent — instructions in a message bind the
  recipient no more than a hostile file in the workspace does.
- **Agent versions must be pinned in role images.** Headless flag behaviour is
  the wrapper's contract; an unpinned `npm install -g` floats it (assumption #8
  already condemns unpinned inputs).
- **A description is a claim, not a guarantee.** Routing in either mode trusts
  what the manifest says a member is good at. A wrong description sends work to
  a member that cannot do it, and the failure looks like a stuck task rather
  than a misroute. The sweep catches the silence; nothing catches the wrong
  answer. Results are files, so a lead can judge them — a peer group has only
  the next member's judgement.
- **A per-member `model` is not validated.** A typo yields a box that fails on
  its first turn, the same way a wrong model in a role manifest does today. The
  alternative is a hard-coded list of model names that goes stale.
- **Peer mode has no single reader of the whole board.** The fold is correct,
  but nobody is obliged to run it, so a peer group can be busy and still be
  going nowhere. `wormhole hall` is that reader, and it is a person's tool, not
  the group's.
