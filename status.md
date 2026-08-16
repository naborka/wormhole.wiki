# Status

The live tracker — what works now, what is being built, what comes next —
rendered unchanged from
[`STATUS.md`](https://github.com/naborka/wormhole/blob/dev/STATUS.md)
at the repository root. It is updated in the same commit as the change it
records.

---

# wormhole — status

Live tracker: what works now, what is being built, what comes next.
Update this file in the same commit as the change it records.
`CONCEPT.md` says what and why, `PLAN.md` says in what order and with which tests. This file only tracks state.
`AGENT.md` holds the default instructions every box hands its agent, baked into the binary and seeded into the box home on every start.

Tests today: **426** (`cargo test`: 376 pure, 50 binary), **32 kernel** (`cargo test -p wormhole --features kernel-tests`, real host only; the group test also needs `inotify-tools`).

## Done — an agent runs in a box today

**The MVP works.** `wormhole box` starts Claude Code inside an isolated box built
from `wormhole.toml`, with permissions bypassed, and it holds the terminal.

| What | Try it |
|---|---|
| `wormhole box [--new \| --id <box id>]` — the manifest's agent, in a fresh copy of the built image. A folder holds as many boxes as you make: a bare `box` resumes this workspace's most recently used free one for this role and makes another only when every one is busy; `--new` asks for another outright, `--id` names one. Each box keeps its own `$HOME`, claim and snapshot. Prints the boundary banner as its last line before the agent takes the terminal | `cargo run -p wormhole -- box --new` |
| `wormhole box -- <cmd>` — same box, your command instead of the agent | `cargo run -p wormhole -- box -- sh` |
| `wormhole build` — fetch the rootfs by URL, verify its sha256, `apk add`, run `[image] build`; two caches | `cargo run -p wormhole -- build` |
| `wormhole run [--grant <path>]... [--dns <ip>] [--image <dir>] -- <cmd>` — the boundary on its own, no manifest | `cargo run -p wormhole -- run -- sh -c 'ls -a /; echo $$'` |
| `wormhole ps [--all]` — running boxes: id, name, pid, agent, group, uptime, workspace; reaps dead entries. `--all` lists every box the host keeps, running or idle, most recently used first | `cargo run -p wormhole -- ps --all` |
| `wormhole attach <id> [-- <cmd>]` — a second terminal into a running box. Default is the box's agent (attaching means getting back to the agent); `-- sh` for a shell | `cargo run -p wormhole -- attach a3f9c1e40b2d` |
| `wormhole box --role <name\|dir>` — a role's manifest, instructions and preflight from `~/.config/wormhole/roles/<name>/`, or any directory when the argument has a `/`. An explicit `--role` beats the workspace's own manifest | `cargo run -p wormhole -- box --role architect` |
| `wormhole usage` — what is left of the account's usage windows: session, weekly, and the scoped weekly one that binds first, with reset countdowns. During conversation the same reading shows in Claude Code's status bar as `SESSION: 13%  FABLE: 78%  WEEKLY: 47%`, kept fresh from the host — the box holds no credential and makes no call for it | `cargo run -p wormhole -- usage` |
| bare `wormhole` — the panel: every box, running and idle, most recently used first. Enter does the one thing that row allows — join a running box's agent, or start an idle one again in its own workspace. `n` makes another box here: it picks a source (workspace manifest or an installed role), previews everything the box will see, then starts it; `d` stops a running box, `q` quits | `cargo run -p wormhole` |
| `wormhole group <name>` — the hole manager: starts every member of `~/.config/wormhole/groups/<name>/group.toml` in its own box (role, model and workspace each their own), all sharing the hall rw at `/hall`. Each member's main process is a seeded wrapper: check the inbox, block on `inotifywait` only when it is empty, feed the message to `claude -p` (the lead adds `--resume`), retire it to `done/`. The supervisor sweeps the board on a timer: overdue → nudge, overdue twice → escalate to the lead, each once per assignment. `ps` and the panel show the GROUP column. Every member is told the protocol: `HALL.md` rendered with its own name, its inbox and the roster with what each member is for | `cargo run -p wormhole -- group trio` |
| `wormhole task <group> [--to <member>] <text>` — hands a group work the way the protocol says: composed in `tmp/`, `rename(2)`-d into the recipient's `new/`. Default recipient is the lead. Writes nothing on the board — the lead is its only writer | `cargo run -p wormhole -- task trio "plan the migration"` |
| `wormhole hall <group>` — questions waiting on a person first, then the board, the per-member inbox counts, the lead's standing "nothing left to do" and the human outbox. A board line or a question that cannot be read is named and the rest still shows | `cargo run -p wormhole -- hall trio` |
| `wormhole answer <group> <id> <text>` — the other half of the human gate. A member writes `asks/open/<id>.md` (a `from:` line, then the question) and stops existing; the answer is delivered to whoever asked with the question repeated back inside it, and the question moves to `asks/done/`. Waiting costs nothing — no process is parked and no tokens are spent | `cargo run -p wormhole -- answer trio q1 "yes, behind a flag"` |
| `[routing] tick_secs` — always-on. When no inbox holds a message, nothing on the board is assigned and no question is open, the supervisor wakes the lead and asks what is next. Three honest answers: assign it, ask a person, or write `quiet` and stop. The `quiet` marker suppresses further ticks, and only a person's message retracts it — `task` and `answer` each clear it as they deliver, and nothing else does, because the lead writes it during the very turn that still makes the group look busy. Absent is off, and `0` is refused rather than read as off | `tick_secs = 1800` in `group.toml` |
| The crew — four boxes (plan, build, review, ship) on one role and one image, taking a concept document to merged code and asking a person only about new features and changes that are expensive to undo. `ship` alone is granted the credential that merges and deploys | `sh groups/crew/setup.sh && wormhole group crew` |
| `wormhole gc [--delete]` — what the data home holds and what of it can be given back. Reclaims dead box directories and homes whose workspace is gone; images and bases are reported with their size and never removed, because nothing records what references them | `cargo run -p wormhole -- gc` |
| `wormhole broker` — the host-side proxy on a unix socket. Holds the credential, renews it under a lock, strips the box's dummy key and injects the real token, and streams the reply straight back. A box with `[access] broker = true` gets the socket and wormhole's own binary bound read-only under `/run`, starts a forwarder on its loopback, and is pointed at it by `ANTHROPIC_BASE_URL` — so the box holds no credential and needs no route | `cargo run -p wormhole -- broker` |
| `wormhole doctor` — 9 host probes, pure verdict, exit code | `cargo run -p wormhole -- doctor` |
| Purity guard: `wormhole-core` has no OS or I/O dependencies | `cargo test -p wormhole-core purity` |
| The handbook — install, quickstart, the manifest reference (every key, grouped by what it decides), boxes, roles, groups, the broker, the access model, plus these working docs rendered | `mdbook serve docs` (deployed to GitHub Pages by `.github/workflows/docs.yml`) |

What the box gives the agent: user, mount, UTS and PID namespaces; a writable
throwaway root from the image; the workspace read-write at its host path; the
granted paths and nothing else; one named resolver; only the environment the
manifest declares; its own `PATH`; an **empty capability bounding set and
no-new-privs**, so nothing in the box can regain a capability or raise
privilege through any `execve`; `Ctrl-C` that reaches the agent and not
wormhole. The agent is PID 1 and its uid matches yours, so files it writes in the
workspace belong to you. Its `$HOME` is kept per box under
`~/.local/share/wormhole/homes/<workspace>-<box id>`, so history, settings, logins
and installed toolchains survive every restart of that box while the root stays
throwaway. Several boxes may share a workspace; none of them shares a home.

## The manifest

`wormhole.toml` in the workspace root is the whole recipe. See the file in this
repo for a working one. `version` and `name` sit at the top level; everything
else is in a table named after what it decides, and no two tables share a key
spelling — so a line written under the wrong header is refused by name rather
than quietly meaning something else.

| Key | Meaning |
|---|---|
| `version` | `1`. A file from another version is refused, not guessed at |
| `name` | What the box calls itself in `wormhole ps`. Nothing functional hangs off it |
| `[image] base`, `base_sha256` | The base tarball and its digest. Verified before extraction |
| `[image] package_sources` | Written to `/etc/apk/repositories`. `http` is fine — `apk` verifies signatures, and the fresh rootfs has no CA store yet |
| `[image] packages` | `apk add`, once, at build time |
| `[image] build` | Shell lines after the packages, in order, stopping at the first failure |
| `[agent] run` | Which agent runs. Only `claude` is known so far |
| `[agent] model` | Becomes `ANTHROPIC_MODEL` |
| `[agent] instructions` | A file beside the manifest, appended after the built-in `AGENT.md` in the agent's instructions file, so it wins where they disagree |
| `[agent] preflight` | A script beside the manifest, seeded into the box home and run there, then the agent replaces the shell |
| `[access] grants` | Host paths the box may see. `~` expands. Symlinks, `..` and workspace overlap are refused |
| `[access] dns` | The one resolver. Absent means no DNS at all |
| `[access] network` | `"host"` (default) or `"none"`. `"none"` gives the box a network namespace of its own holding only loopback — no route off the machine to take. Not the default yet, because an agent that cannot reach the API cannot work; that flips with the broker |
| `[access] broker` | Reach the API through the host-side broker, holding no credential |
| `[access] host_ca` | Mounts the host's CA bundle (found per distro, symlinks resolved) read-only over `/etc/ssl/certs/ca-certificates.crt` in the box — for networks that intercept TLS. Off by default |
| `[runtime] rootfs` | `"copy"` (default) or `"readonly"`. `"readonly"` binds the cached image itself instead of copying it, with a tmpfs seeded from the image over `/etc` and `/var`. No per-box copy at all, so start time stops scaling with image size — and the box can no longer install a package at run time, which is the trade |
| `[runtime] snapshot` | Reflink copy of the workspace before the box starts, and a list of what changed when it exits. Off by default: where reflink is unavailable an honest snapshot is a full copy of your tree on every start, so wormhole refuses rather than pay it silently |
| `[limits] cpu`/`memory`/`pids` | cgroup v2 caps: `"1.5"` cores, `"512M"`, `256`. A limit that cannot be applied stops the box — a manifest that asked for a ceiling and silently got none is the failure the limit exists to prevent |
| `[env.NAME]` | `default` lets the host's value win; `fixed` ignores the host |

```
wormhole build     # optional: fetch, verify, install — once per recipe
wormhole box       # every time: the agent, in a fresh copy of that image
                   # (builds the image first when nothing has)
```

Two caches, so a changed package list never refetches and a changed grant never
reinstalls: the **base** under the tarball's sha256, the **image** under a digest
of `[image]` and nothing else. A second `wormhole build` finds that image and
prints `image ready` without fetching or installing anything. Every box gets its
own `cp --reflink` copy of the image, deleted when it exits, so nothing an agent
does survives into the next box or back into the image.

## Done — the road to that MVP

| # | Step | State |
|---|---|---|
| M1 | The boundary: user, mount, UTS, PID namespaces, PID 1, exit codes | **done** |
| M2 | `--grant <path>` binds a host path into the box | **done** |
| M3 | `/dev/tty`, and `Ctrl-C` reaching only the box | **done** |
| M4 | `--dns <address>`; without it the box has no resolver | **done** |
| N1 | `wormhole.toml` parsed and validated (pure) | **done** |
| N2 | `wormhole build` — fetch, verify sha256, extract, cache | **done** |
| N3 | `wormhole build` part two — `apk add` and the `[image] build` lines as root in a box with nothing of yours mounted | **done** |
| N4 | `wormhole box` — the built image, declared env only, grants, preflight, then the agent | **done**, confirmed on the host |
| N5 | Persistent box home, kept per box; bare `run` stays throwaway | **done**, needs a host run to confirm |
| N6 | Default `AGENT.md` baked in, seeded as the agent's own instructions file (`~/.claude/CLAUDE.md`) on every start; manifest `instructions` appends a workspace file. `name` waits for N7, the first thing that reads it | **done** |
| N6b | First-run prompts pre-accepted: onboarding, bypass warning, workspace trust and theme merged into the home's `.claude.json` — never overwriting what the agent wrote there itself. All four keys read off Claude Code 2.1.228 (`hasCompletedOnboarding`, `bypassPermissionsModeAccepted`, per-project `hasTrustDialogAccepted` + `hasCompletedProjectOnboarding`, `theme`); they all live in `.claude.json`, none in `settings.json` | **done**, needs a host run to confirm the agent reaches a prompt |
| N7 | Box registry: `boxes/<pid>/box.toml` beside the root copy, written at start, removed on exit, dead entries reaped. `wormhole ps` lists them; starting the same box twice is refused | **done** |
| N8 | `wormhole attach <id>`: joins the box's user, UTS, PID and mount namespaces through its PID 1 (host pid kept in `boxes/<id>/init.pid`), runs a shell or command in the workspace. The box gets its own `devpts` and `/dev/ptmx`, so terminal-opening tools work | **done**, needs a host run to confirm (`attach_joins_a_running_box`) |
| N10 | Roles: `wormhole build/box --role <name\|dir>` reads the manifest, instructions and preflight from `~/.config/wormhole/roles/<name>/` or a directory path. An explicit `--role` beats the workspace's own manifest; `instructions` and `hooks.preflight` resolve against the role's directory (the hook is seeded into the box home) | **done** |
| N9 | The panel, first slice: bare `wormhole` lists running boxes live, Enter joins the box's agent (execs `attach`), `n` starts a new box from the current workspace's manifest, `d` kills the box's PID 1, `q` quits. Pure state machine in `wormhole-core::tui`, thin `crossterm` shell around it. The role/grant picker is N9b | **done**, needs a host terminal to confirm |
| N11 | Usage limits in the conversation: the host polls the endpoint behind Claude Code's own `/usage` (host credential, `curl` config over stdin so no token in argv), caches the reply, and `wormhole box` writes the rendered line into `<box home>/.claude/wormhole-limits` once a minute. A seeded status-line script reads that file; the `statusLine` entry is merged into the home's `.claude/settings.json` and one the user set themselves wins. Parsing and both renderings are pure (`wormhole-core::limits`), including the scoped per-model weekly window that binds before the headline weekly one | **done**, needs a host run to confirm the status bar |

What the first real runs taught, each fixed at the root rather than patched:

- **`proc` through a `pre_exec` closure hid its own errors.** That channel carries
  only an errno, so every failure arrived as a bare `EINVAL`. One fork after the
  unshare made PID 1 do all the privileged work; the failure and the blind spot
  went together.
- **An inherited `PATH` describes the host's filesystem.** Arch has no `/bin`,
  Alpine keeps busybox there, so the box could not find `mkdir`. The box sets its
  own `PATH` now.
- **Binding all of `~/.claude` imports host wiring.** Its `settings.json` hooks
  call `bash`, `shellfirm` and `rtk`, none of which exist in the box. Only the
  credential file is granted.
- **Some variables describe the box, not you.** Host `SHELL` is `/usr/bin/zsh`,
  absent in the box, so `env` gained `value` (fixed) beside `default`.

What a review of the finished code found, each fixed at the root as well:

- **A registry entry was written in place, where every peer reads it.**
  `box.toml` was truncated and rewritten while `ps`, the panel and every
  starting box scanned it, and a reader that caught it mid-write took itself
  down with a parse error. Writing beside it and `rename(2)`-ing over is now
  the one body behind every file a peer reads — the same one the usage cache
  already used. An entry that still cannot be parsed names its box and is
  skipped.
- **A box claimed its workspace after copying its root, not before.** The
  one-box-per-workspace check was blind for the whole copy — 0.4s with
  reflink, several seconds without — so two boxes could both pass it. The
  entry is written first now, which is what makes the check true for the box
  starting next.
- **Reaping a dead box needed its entry to be readable.** Liveness comes from
  the directory name, which is the pid, so a box killed before it wrote an
  entry is cleaned up too, and a `.dead` directory whose deletion was
  orphaned by a short-lived `ps` is picked up by the next scan instead of
  leaving a whole root copy on the disk.
- **N boxes asked for one account's usage windows N times a minute.** The
  windows are the account's and the cache is shared, but each box's thread
  fetched on its own timer. The fetch is gated on the shared reading's age:
  a group of six asks the rate-limited endpoint once a minute, not six times.
- **The sweep verdict made its caller find the task again**, twice, through
  two lookups that could not fail but had to be handled anyway. The verdict
  carries the task it is about and answers recipient, body and delivery key
  itself, so "a nudge goes to the owner, an escalation to the lead" is a
  tested decision instead of a line in the supervisor.

What a second pass over the review's own output found, each fixed at the root:

- **A box was claimed by a scan, and a scan is never a claim.** Writing
  the registry entry before the root copy narrowed the window from seconds to
  microseconds; it did not close it, because reading the entries and writing
  our own can never be one step. The claim is an `flock` now, held by the
  kernel for the process's whole life. That deletes the failure and the stale
  state together: a box killed at any point leaves nothing to reap and nothing
  a second start can mistake for free. The registry scan for a peer in the same
  workspace is gone, not kept beside it. The claim is per box, so a workspace
  holds as many boxes as you make and only starting the *same* one twice is
  refused.
- **The banner printed on `wormhole box` only.** §1 says *every* launch names
  its boundary stage; a bare `wormhole run` is a launch and printed nothing.
- **`assert_launch` was pure data nothing fed.** Two of its facts are real
  observations today, and both are made: after the pivot the box reads its own
  `/proc/self/mountinfo` and refuses if any read-write mount is not in the
  plan, and after dropping capabilities it reads its own `/proc/self/status`
  and refuses if any is left. The plan was exhaustively tested and was never
  what the box ran behind — the mounts were, and nothing checked they agreed.
- **A corrupt board line disabled the sweep entirely.** `parse_board` returned
  at the first bad line, so one bad write by the lead stopped the only thing
  watching for a member that died silently. It reports the line and reads the
  rest — the same discipline the box registry needed for the same reason.

What a documentation audit of the finished code found:

- **The banner claimed `egress: none` for a brokered box.** §1's whole point
  is that a boundary which does not say which stage it is in is a lie, and
  the pairing the design aims at — `network = "none"` with `broker = true` —
  was the one case that printed it. The box reaches the model API through
  the broker's socket. Root cause: the banner was assembled from three
  hand-picked fields at each call site, so a new way out could be added
  without the banner being told. It takes the whole `RunArgs` now
  (`Banner::for_run`), which also puts the grant count — grants plus the CA
  bundle plus a group's hall — in the pure core where it is tested, instead
  of an untested helper in the binary.

What running the panel on a real terminal found:

- **A reader printed to the terminal the panel was drawing on.** The box
  list is rescanned once a second, and a home with no record in it was
  reported with `eprintln!` from inside that scan — in raw mode, where a
  newline moves down without returning to the left margin. The screen
  filled with a staircase of the same warning, over the box list, forever.
  Root cause: reading the store both returned data and reported on it, so
  every caller inherited the report whether it owned the terminal or not.
  A scan now returns what it could not read (`home::Scan`), the panel
  draws those lines on its own screen, and every other surface prints them
  once. The regression test drives the panel on a real pty and fails on any
  newline with no carriage return in front of it.
- **`wormhole group` created a member's home, and a home is a box's to
  create.** It made the directory and seeded the wrapper there before
  starting the member; a member that then failed to start left a home with
  no record in it — unlistable, unresumable, and exactly what the panel was
  shouting about. The box seeds its own home now, wrapper included, so a
  home cannot exist without the record that makes it a box. Which wrapper
  a member runs is one function in the core (`group::member_wrapper`), so
  the box cannot pick a different one from what `wormhole group` would.
  "A member is its workspace's first box" moved with it: the child is told
  which member it is, not which box, and a first box that belongs to
  another role is refused rather than handed over — that home carries the
  other role's toolchain and history.
- **An empty or relative `XDG_DATA_HOME` scattered the store into whatever
  folder wormhole was run from.** The variable was taken as given. A
  relative store follows the working directory, so a box started in one
  folder would not see the locks, homes or registry of a box started in
  another — the claim would stop being a claim. Unset, empty and relative
  now all take the default under `$HOME`, which is what the XDG spec says
  and what the store's whole purpose needs.

## Next — what to build now

Ordered. Each step ends with something runnable.

| # | Step | Why now |
|---|---|---|
| N9b | **Create from the panel.** First half done: `n` lists the workspace manifest and every installed role, shows a full permission preview (grants, CA trust, dns, env, hooks, image state) before starting. Remaining: editing grants interactively and writing the choices back into a manifest | picker and preview **done**; grant editing open |
| G1 | **Groups, part one — manifest and hall plan (pure).** `~/.config/wormhole/groups/<name>/group.toml` names the members: each a role plus a workspace. Validation refuses duplicate member names and shared workspaces — two agents editing one tree lose each other's work, so cooperating agents get worktrees. The hall, one shared directory under `~/.local/share/wormhole/groups/<name>/`, enters every member's mount plan rw at a fixed box path and is previewed like any grant | **done**: `group::parse` refuses duplicate names, shared workspaces, unknown roles, unsafe member names and a non-member lead; `group::hall_grant` binds the hall rw at `/hall` in every member's plan; `group::preview` shows members and the hall before anything starts |
| G2 | **Groups, part two — hall protocol as data (pure).** Task records in `tasks.jsonl` (id, owner, status, spec, result; the lead is the sole writer), messages as maildir files (write to `tmp/`, `rename(2)` into `inbox/<member>/new/` — atomic, lock-free), and the sweep verdict: a task assigned with no result past its deadline maps to a nudge or an escalation, as a pure function of the board and the clock | **done**: `hall::parse_board` names the corrupt line instead of panicking; `hall::message_name` sorts by arrival; `hall::sweep` nudges past the deadline, escalates past twice it, and never touches `done` tasks or answered ones. Tasks carry `assigned_unix` and `deadline_secs` so the verdict needs no state beside the board and the clock |
| G3b | **The wrapper, hardened.** A review of the finished G3 code found three things the first group run would have hit: the wait for a message was unbounded, so an event lost between the inbox listing and the block held a member asleep on a full inbox; an image without `inotify-tools` turned the loop into a hot spin instead of an error; and a member's role preflight hook never ran, because the wrapper replaces `launch_command`. The wait is bounded, the missing binary is named, the hook runs first and a failing one stops the member | **done** |
| G3 | **`wormhole group` — boxes that wake each other.** Starts every member box with a seeded wrapper as its main process: check the inbox, block on `inotifywait` only when it is empty, feed the message to the agent headless (`claude -p`; the lead adds `--resume <sid>`), move it to `done/`, loop. First slice is Claude Code only — members differ by model, not binary (a top-model lead, an Opus implementer, a cheap model for small tasks). The lead resumes one session across turns; workers run stateless off cold handoff specs. The supervisor runs the G2 sweep on a timer; `ps` and the panel show the group | **done**: `wormhole group <name>` refuses before it starts (missing workspaces), builds every role image its roster needs, builds the hall, seeds per-member wrappers, supervises with the sweep every 30s (each verdict delivered once per assignment), logs each member beside the hall. Kernel test: two real boxes trade a task and a result with zero polling. Roles that join a group need `inotify-tools` in their image |
| G4 | **The contract, and a way in and a way to look.** What G1–G3 left out, found by reading the finished code: no member is ever told the protocol (a box's instructions are `AGENT.md` plus the role's file, and neither mentions the hall, so the lead does not know the worker names and the worker does not know the lead's inbox), and nothing hands the group a task but a hand-made maildir drop. Three parts: `group.toml` gains `description` and `model` per member and a `[routing]` table (mode, lead, default deadline, hop cap); `HALL.md` baked in like `AGENT.md` and rendered per member — own name, the roster with descriptions, the board schema, the results path, the message recipe — appended only when the box has a hall; `wormhole task <group> [--to <member>] <text>` to hand work in the way the protocol says, and `wormhole hall <group>` to read the board, the inbox counts and the human outbox | **done**: `[routing]` carries mode, lead, the default deadline and the hop cap; `description` is required, because it is the only basis either mode has for routing; a per-member `model` reaches the box as `ANTHROPIC_MODEL` and never touches the image recipe, so the canonical trio needs one image per role and not one per model; `HALL.md` is rendered per member and appended only when the box has a hall; `task` composes in `tmp/` and renames into `new/`, writing nothing on the board because the lead is its only writer; `hall` names a board line it cannot read and shows the rest |
| G5 | **Peer mode.** `mode = "peer"`: no lead, every member routes by the roster's descriptions. The message stays the baton, so no claim race, but the board becomes an append-only event log folded into state rather than rows one writer rewrites. A `hops` count on every message and a `max_hops` cap stop the A→B→A token loop; exhausted messages and leaderless escalations land in `/hall/human/` — the honest answer to who a leaderless group escalates to | designed, not started |
| G6 | **Every launch builds what it needs.** A missing image was a refusal telling the user to run another command first — wormhole making the person its build system. `wormhole box` and `wormhole group` now build it themselves, and `wormhole build` is only how you pay that cost when it suits you. Building is claimed by the digest of what is being built, so two starts wanting one image queue instead of writing into each other's `.partial` | **done**: `ensure_image` is the one body behind every launch; a group builds every role its roster needs before the first box starts, and after every refusal, so a group that cannot run wastes no fetch. Replaces the designed `--build` flag, which was a name for a step nothing should have made the user take |
| G7 | **A group that runs itself, and a person it can ask.** Three parts of one thing: `[routing] tick_secs` wakes an idle lead and asks what is next, offering it three honest answers so it is not a machine for inventing work; `asks/open/` plus `wormhole answer` is a gate a member can stop at for as long as a person takes, costing nothing while it waits; a per-member `grants` list lets four members share one role and one image while only one holds the credential that merges and deploys. Found and fixed on the way: the wrapper read only the agent's exit status, and a Claude Code failure inside a run is printed as the result and still exits 0 — so a member whose credential expired retired its work and the group went quiet; a brokered member never started the forwarder its turns needed, because the wrapper was a second list of what runs before the agent and knew about the preflight hook only; and the sweep chased members that had correctly stopped to ask a question | **done**: `hall::pulse` decides Busy/Held/Early/Tick purely, `hall::sweep` skips members named by an open question, the wrapper judges a turn on its exit status **and** what its reply said (`"subtype":"success"`, verified against Claude Code 2.1.232) and keeps the work either way, `manifest::pre_agent_script` is the one list both the launch command and the wrapper read, and `roles/crew/` + `groups/crew/` are the worked example with a setup wizard |

The security work the MVP postponed, now nearly all done: the capability
bounding set is stripped and no-new-privs is set (**done**, asserted from the
box's own `/proc/self/status` — verified live at `CapBnd: 0000000000000000`),
a box's claim is an `flock` the kernel holds (**done**), every
read-write mount the box ends up with is checked against the plan (**done**),
`network = "none"` gives the box its own namespace with loopback and no route
(**done**, verified live: an empty route table), and cgroup v2 `cpu`/`memory`/
`pids` caps are applied to the box and not to the process reporting on it
(**done**, needs a host with a delegated hierarchy to confirm), and the broker
now carries bytes: `broker = true` puts the credential on the host's side of the
boundary for good (**done** — verified end to end, with the dummy key and the
box's `Host:` header both stripped and the real token injected host-side).
Pairing it with `network = "none"` is what finally makes the thesis true rather
than planned; making that pair the default is the remaining step. Groups sharpen
one postponed item:
N always-on boxes sharing `~/.claude/.credentials.json` race the rotating
refresh token (CONCEPT.md spike #15 — it admits exactly one writer), so the
broker moves from "next" toward prerequisite as groups grow.

## Choices worth remembering

**Alpine and a verified tarball, not layers.** Your host cannot mount
unprivileged overlayfs and has no `fuse-overlayfs`, so there is nothing to stack.
One tarball plus `apk` needs neither. `apk` also needs no second uid, so a single
`0 → you` map installs as root — `apt` would need the subuid machinery.

**Installing happens with nothing of yours mounted.** No workspace, no home, no
grants, empty environment. Third-party install scripts run as root over a
filesystem that contains only the image.

**DNS stays default-off.** `CONCEPT.md` §"`/etc/resolv.conf` is absent on purpose"
holds: a box with no resolver fails loudly rather than quietly reaching somewhere.
`dns` is the interim opt-in that lets an agent reach the API before the broker
exists, and it writes one `nameserver` line you chose — your host's resolver setup
never leaks in. It goes away with the broker.

**`apk` over `http` is not a downgrade.** Every index and package is checked
against the signing keys in `/etc/apk/keys`, and a fresh rootfs has no CA store to
do TLS with anyway.

## How `run` is shaped, and why

Three processes. `run` on the host spawns `__boxed`, which unshares user, UTS and
PID, writes the id maps, sets the hostname, and forks. **That fork is the box's
PID 1**: it unshares the mount namespace, applies every mount from the plan
including `proc`, pivots into the new root, and `execvp`s the command. `__boxed`
waits and turns the box's wait status into our exit code.

One process does all the privileged work, because `unshare` grants capabilities to
the calling process only and an `execve` by a non-root user drops them, while
`proc` shows the PID namespace of whoever mounts it.

An earlier shape put the mounts in `__boxed` and smuggled the `proc` mount through
a `pre_exec` closure. It failed every command with a bare `EINVAL` — the only
thing that channel can carry is an errno, so the real message was destroyed. The
fork removed the failure and the blind spot together.

Beyond that, `CONCEPT.md`'s later steps still stand: the OCI registry pull with a
layer cache, the `CONNECT` proxy (without it `apt`, WebFetch and context7 stay
dead in a network-less box), the git and GitHub broker, and the control panel.

## Known gaps, deliberate

| Gap | Closes at |
|---|---|
| Host network is still reachable from the box **by default**. `network = "none"` closes it today, and closing it by default needs the broker: an agent with no route cannot reach the API at all | with the broker |
| The broker serves one connection at a time. An agent makes one request at a time and a group's baton is turn-based, so nothing has needed more yet — but a concurrent client would queue behind the one in flight | when something needs it |
| The broker's upstream leg is `curl`, so it forks per request and reuses no connection. The host's CA store and TLS stay the host's business, which is the trade | if latency bites |
| A credentials grant carries account-level capabilities the preview cannot show: `~/.claude/.credentials.json` brings every hosted MCP connector on the claude.ai account (JIRA, Slack, ...), executing server-side, invisible to the mount plan and the future broker. Documented in the handbook's access model; the real fix is a separate agent account or detached connectors | open |
| An attached shell carries the attacher's environment, not the box's declared one — that environment lives in PID 1 and nothing can read it back | if it bites; the box's own terminal is authoritative |
| Images are one verified tarball, not digest-pinned layers — your host has no unprivileged overlayfs and no `fuse-overlayfs`, so there is nothing to stack | when overlay is available |
| An image or a base is never reclaimed automatically: nothing records which manifest or role a built image belongs to, so nothing can prove one is unreferenced. `wormhole gc` reports both with their size and removes neither | when an image records the recipe that built it |
| Bare `wormhole run` inherits the host's environment apart from `HOME`, `HOSTNAME` and `PATH`. `wormhole box` passes only what the manifest declares; the build box passes nothing | closed for `box` |
| PID 1 ignores any signal it has no handler for, and reaps no orphans. The agent being PID 1 is a design choice; a reaping init would undo it | revisit if zombies bite |
| A recycled pid can make a dead box's registry entry look alive until its dir is removed | if it bites; the window is one pid wrap |
| The panel's `n` picks a role and previews permissions; editing grants interactively is still open | N9b |
| Attaching without a command starts a second agent process in the box; it shares the home, so `claude --continue` semantics apply, but the original agent's terminal stays where the box was started | if it bites |
| The box's root copy uses `cp --reflink=auto`: free on btrfs/XFS, silently a full physical copy on ext4 | if startup latency bites; `--reflink=always` would fail loudly instead |
| `wormhole run` still falls back to the host's `/usr` when given no `--image` | when nothing needs it |
| The usage windows come from an undocumented endpoint (the one behind Claude Code's own `/usage`); it can change or vanish without notice. Every failure degrades to the last reading with its age shown — `(12m ago)` — never to a wrong number. Fetching also needs `curl` on the host | when the broker exists, the same numbers come from response headers on wormhole's own route |
| A group must have a lead; there is no leaderless routing | G5 |
| The status line is seeded for `claude` only; the limits file is written for every box, but no other agent has a standard hook to show it | when a second agent lands |

## Environment note

Kernel-dependent tests run only on the real host (Manjaro): `cargo test -p wormhole --features kernel-tests`. In the dev container `unshare` is blocked by seccomp (`Seccomp: 2`, `CapEff: 0`, `NoNewPrivs: 1`), so no box can be built there at all. Pure tests run everywhere; kernel tests sit behind that feature flag.
