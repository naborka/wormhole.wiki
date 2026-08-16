# Groups

A group can be one box or several. One is the shape to reach for first —
the measured evidence says extra agents make a coding task worse, not
better, and [the crew](guide-crew) opens with the numbers. A group of one
still gets everything on this page: it wakes itself when idle, it can ask
you a question and wait, and it is told it is alone rather than told to
delegate to nobody. Add members for what a second box *is* — a credential
it does not hold, a context that has not read the code — not for what you
hope it will do better.

A group is several boxes started together: each member gets its own
[role](guide-roles), its own workspace and its own kept home, and they all
share one directory — the **hall** — bound read-write at `/hall` in every
member.

Members talk by moving files. A message is composed in the recipient's
`inbox/<member>/tmp/` and renamed into `inbox/<member>/new/`; that one
`rename(2)` is the message, the wake-up and the baton at once. A member's
main process is not the agent but a small wrapper: it checks its inbox,
blocks on `inotifywait` when the inbox is empty, feeds the oldest message
to the agent headless, retires it to `done/`, and loops. An idle member
costs nothing — no process is waiting on a prompt, no one is polling, no
tokens are spent.

`wormhole group` supervises: it holds the members' pids and sweeps the
board on a timer, because the one thing agents cannot do for themselves is
notice that a member died silently.

Every member is told what the hall means: its box's instructions are
wormhole's built-in `AGENT.md`, then the hall protocol rendered for that
member — its own name, its inbox, the roster with what each other member is
for, the board's schema, where a result goes, the message recipe — then the
role's own file, which still wins where it disagrees. That text is appended
only when the box has a hall, so a solo box never grows a protocol it
cannot use.

## 1. Install every member's role

A group attaches roles that already exist. Install each one:

```sh
ln -s "$(pwd)/roles/alphaca" ~/.config/wormhole/roles/alphaca
```

`wormhole group` builds every role image the roster needs before it starts
the first box, so nothing here has to be built by hand. `wormhole build
--role alphaca` still does one ahead of time.

Every role that joins a group needs `inotify-tools` in its `[image]`
`packages` — the wrapper blocks on `inotifywait`. A role without it burns
a core spinning instead.

## 2. Give every member its own workspace

A workspace can hold several boxes, but a group still refuses to put two
members in one: two agents editing one tree overwrite each other's
uncommitted work and share one git index. Give each member its own
**clone**:

```sh
git clone git@github.com:you/proj.git ~/work/proj-heavy
git clone git@github.com:you/proj.git ~/work/proj-cheap
```

Not a `git worktree`. A worktree's `.git` is not a directory but a line
of text pointing back into the main checkout —
`gitdir: /home/you/work/proj/.git/worktrees/heavy` — and a member box
sees only its own workspace. Inside the box that path does not exist, so
every git command in it answers `fatal: not a git repository` and the
member cannot commit, diff or even read its own history.

Clone from the remote rather than from a local path, so `origin` is
somewhere the box can also reach. A local clone's `origin` is a host
directory that is not mounted, and `git fetch` in the box fails the same
way.

A group whose members share a workspace is refused before anything starts.

## 3. Write the group definition

`~/.config/wormhole/groups/<name>/group.toml`, written by hand like a role:

```toml
version = 1

[routing]
mode = "lead"                  # "peer" is designed, not built
lead = "arch"
deadline_secs = 900            # how long before the sweep chases a task
max_hops = 12                  # peer mode's loop cap
tick_secs = 1800               # leave out to only ever answer a person

[[members]]
name = "arch"
role = "alphaca"
workspace = "~/work/proj"
description = "Owns the plan. Splits work, judges results, never writes code."

[[members]]
name = "heavy"
role = "builder"
workspace = "~/work/proj-heavy"
model = "claude-opus-5"        # overrides the role's [agent] model
description = "Writes the hard code. Takes one whole feature at a time."

[[members]]
name = "cheap"
role = "builder"
workspace = "~/work/proj-cheap"
model = "claude-haiku-4-5-20251001"
description = "Small mechanical jobs: renames, formatting, test scaffolding."
grants = ["~/.config/gh"]      # this member alone, on top of the role's
```

Every top-level key must sit above the first `[table]` header — the TOML
rule that bites, which is why `lead` lives under `[routing]`.

`description` is **required**. It is the only basis the lead has for
deciding who gets a piece of work, so a member without one could never be
sent any; a group that omits it is refused rather than left unroutable.

`model` is optional and overrides the role manifest's `[agent] model`. It
reaches the box as `ANTHROPIC_MODEL` and is no part of the image recipe,
so `heavy` and `cheap` above share one built image despite answering on
different models. Without it each would need its own role and its own
multi-gigabyte build.

`grants` is optional and names host paths **this member alone** sees, on
top of the ones its role already gives everyone. It is the same argument
as `model`, one step further: a mount is no part of an image recipe, so
members of unequal power share one role and one build. It is what lets
the member that merges and deploys hold that credential while the members
that read a repository full of somebody else's text do not. Every one of
them is printed under its member in the preview, before any box starts.

Grants are **added**, never replaced. A member that could drop its role's
grants would start without the credential its agent needs.

`tick_secs` is what makes a group always-on. When no inbox holds a
message and nothing on the board is assigned, the supervisor wakes the
lead and asks it what is next — see [running by itself](#8-running-by-itself). Leave the key out and the group moves only when a person sends
it something; `tick_secs = 0` is refused, because zero is an interval and
not an off switch.

`lead` must name a member. The lead's wrapper resumes one Claude Code
session across turns, so it keeps its plan; workers run stateless, every
task a cold handoff. A member's name becomes a directory in the hall, so
it must be letters, digits, `-` or `_`.

Refused before the first box starts, never halfway through: a duplicate
member name, two members on one workspace, a role that is not installed, a
lead that is not a member, a role with no built image, a workspace that
does not exist.

## 4. Start the group

```sh
wormhole group trio
```

It prints the preview — every member with its role and workspace, and the
hall each of them will see read-write — creates the hall, starts one box
per member, and stays in the foreground as the supervisor. It exits when
the last member is gone.

Each member is its workspace's *first* [box](guide-boxes), and the box is
what knows that: it seeds its own home, wrapper included, freshly on every
start. Restart the group and every member gets its own home back, history
and all; a member whose box is already running is refused rather than
started twice. `wormhole ps --all` lists them like any other box.

The hall it creates:

```
~/.local/share/wormhole/groups/trio/
  hall/
    tasks.jsonl           # the board: id, owner, status, deps, spec, result
    inbox/<member>/tmp/   # compose here…
    inbox/<member>/new/   # …then rename in: atomic, lock-free
    inbox/<member>/done/  # the wrapper moves consumed messages here
    results/<task>.md     # cold handoffs: full spec in, full report out
    asks/open/<id>.md     # questions waiting on a person
    asks/done/<id>.md     # …and the ones answered
    quiet                 # the lead's "there is nothing left to do", and why
    human/                # what nothing could route: a person's to read
  logs/<member>.log       # each member box's output — beside the hall, not in it
```

Logs are deliberately outside the hall: the hall carries protocol files
only, and one member's transcript is not protocol.

Restarting a group keeps its board and any unread messages — creating what
exists already is a no-op.

## 5. Hand it a task

```sh
wormhole task trio "Split the migration into steps and assign them"
wormhole task trio --to heavy "Port the payments module"
```

Without `--to` it goes to the lead. It writes nothing on the board: the
lead is the board's only writer, and a second writer reaching in from the
host is the failure that rule exists to prevent. An unknown `--to` is
refused, naming the members that do exist.

Underneath it is the protocol and nothing beside it — the message is
composed in the recipient's `tmp/` and renamed into `new/`, exactly what a
member does. Doing it by hand is the same three lines:

```sh
H=~/.local/share/wormhole/groups/trio/hall
printf 'Plan and delegate: make the auth module testable.\n' > "$H/inbox/arch/tmp/m1"
mv "$H/inbox/arch/tmp/m1" "$H/inbox/arch/new/m1"
```

Compose in `tmp/` and rename — never write straight into `new/`. A half-
written file in `new/` is a message the wrapper will happily feed to an
agent mid-write.

Message names sort by arrival, so a real name is a timestamp and a
sequence: `0000001700.0001.you`.

## 6. Watch it

```sh
wormhole hall trio    # questions first, then the board and the inboxes
wormhole ps           # the GROUP column names each member's group
```

`wormhole hall` is how a person finds out that a group is busy and going
nowhere. A board line the lead wrote badly is named by its line number and
the rest still shows.

The raw files, when you want them:

```sh
tail -f ~/.local/share/wormhole/groups/trio/logs/arch.log
cat ~/.local/share/wormhole/groups/trio/hall/tasks.jsonl
ls ~/.local/share/wormhole/groups/trio/hall/inbox/*/new
```

The supervisor prints what it sweeps. A task that is `assigned` with no
result past its deadline gets its spec dropped again (a nudge); past twice
the deadline the lead is told the task is stuck (an escalation). Each
verdict is delivered once per assignment, so a stuck task is not re-nudged
every thirty seconds; reassigning it arms the sweep again. Deadlines live
on the board's task rows, which the lead writes — a task with no
`deadline_secs` can never be overdue.

A member with an open question is never chased. Silence and waiting look
identical from the board, and the sweep exists for the first: nudging a
member that stopped to ask something wakes it with the spec again and no
answer, and buys a turn of the same question. Which members are waiting
is read from the questions themselves, each of which names who asked, so
nothing has to be written on the board for it to be true.

## 7. Answer its questions

A member that reaches a decision a person should make writes it to
`asks/open/<id>.md` and stops. Stopping costs nothing: a member does not
exist between turns, so there is no process parked and no tokens spent
while you think.

`wormhole hall` shows any waiting question first, above the board, with
the command that answers it:

```
waiting on you:
  q1  from arch
    Drop Python 3.9 support?
    answer: wormhole answer trio q1 "…"
```

```sh
wormhole answer trio q1 "Yes — it is out of support and nothing pins it."
```

The answer is delivered to whoever asked, with their question repeated
back inside it, because nothing on the other side remembers asking: a
worker is stateless by design and a lead's session may have been
compacted since. The question then moves to `asks/done/`.

While any question is open the group is held: no tick wakes the lead, and
the sweep leaves the asker alone. That is the point — a group that walks
past its own question decides for itself the thing it just said a person
should decide.

## 8. Running by itself

With `tick_secs` set, the supervisor watches for a group that is not
moving at all — every inbox empty, nothing assigned on the board. That is
the one failure a group of agents cannot see for itself, because every
member is asleep and a sleeping member notices nothing.

When it finds one, and the interval has passed, it wakes the lead and
tells it that nothing is in flight. The lead has exactly three honest
answers, and the message names the file for each:

1. assign the next thing;
2. put a question to a person — `asks/open/<id>.md`, and stop;
3. say there is nothing left — write why to `quiet`, and stop.

The `quiet` file is what stops an idle group re-deciding every interval
forever. While it is there no tick fires, and only a person's message
retracts it: `wormhole task` and `wormhole answer` each remove it as they
deliver.

Nothing else does, and that is deliberate. The lead writes the file
*during* the turn that is still holding the message making the group look
busy — so a supervisor that cleared it on "work is moving" would delete
the answer it had just asked for, and ask again every interval forever. It
is also why nothing needs to: with every member asleep and the marker in
place, no work can start except a person's.

`wormhole hall` shows it, so a finished group and a dead one do not look
alike:

```
the lead says there is nothing left to do:
  Everything in CONCEPT.md is built and merged.
  it stays asleep until work moves again or you send some: wormhole task trio "…"
```

Every tick is one turn of the lead's model, so `tick_secs` is also the
throttle: raise it if a group is costing more than it produces.

## When a member's agent will not start

A turn that failed is not a turn that was done. The wrapper checks both
the agent's exit status and what its reply said — a failure inside a
Claude Code run is printed as the result and still exits 0, so neither
alone is enough — and on failure the message stays exactly where it was
and is offered again, with a wait that grows to five minutes.

Nothing is lost and nothing is silently retired. After three failures in
a row the member writes a note into `human/`, because this is the failure
no agent can route around: the lead cannot reassign work to a box whose
agent will not start, and the sweep watches the board, which a member
that never ran never wrote to.

## Stopping

`Ctrl-C` the supervisor, or stop members one at a time from the panel
(`d`) or with `kill`. The supervisor exits by itself once every member is
gone.

## What is not built yet

**Leaderless routing.** `mode = "peer"` parses, and nothing runs it. Every
group today has a lead, and the lead is the board's only writer. In peer
mode there is no lead: every member reads the roster and decides who holds
the work next, the board becomes an append-only log folded into state
rather than rows one writer rewrites, and a `hops` count capped by
`max_hops` stops an A→B→A loop burning tokens forever. Messages that run
out of hops, and escalations with no lead to take them, land in
`/hall/human/` — the honest answer to who a leaderless group escalates to.

**A description is a claim, not a guarantee.** Routing trusts what the
manifest says a member is good at. A wrong description sends work to a
member that cannot do it, and the failure looks like a stuck task rather
than a misroute. The sweep catches the silence; nothing catches a wrong
answer. Results are files, so a lead can judge them.
