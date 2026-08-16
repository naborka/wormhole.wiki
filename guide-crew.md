# The crew

The crew is a worked example of a [group](guide-groups): four boxes that take
a project from its concept document to merged, released code, and ask you
only about the things you should decide.

It ships in this repository, in `roles/crew/` and `groups/crew/`. Read it
as a starting point to copy and change, not as a product — the parts it is
made of are the group machinery, and everything it does you can do
differently.

## What it is made of

| Member | Model | What it is for | What it alone can reach |
|---|---|---|---|
| `arch` (lead) | Opus | Owns the plan and the board. Decides what is next, splits it, judges every result. Writes no code. | — |
| `build` | Opus | Writes the code on a branch in its own clone and pushes it. | — |
| `check` | Opus | Reviews a pushed branch against the task, runs the tests. Never edits it. | — |
| `ship` | Sonnet | Opens the pull request, merges it, runs the release. | `~/.config/gh` |

All four run **one role and one built image**. What separates them is the
roster: the model each answers on, what each is for, and — for `ship`
alone — the credential that can merge and deploy.

One caveat the crew owes you, from the same study: mixing model strengths
is the one choice it argues against directly — "centralized heterogeneous
configurations underperform their strong-model homogeneous counterparts by
a mean of 12.6 percentage points". `ship` answers on Sonnet because it
does git, not judgement. If you put a cheaper model anywhere that thinks
about the code, expect that finding to apply to you.

That last row is the whole reason this is four boxes and not one agent.
The members that read the repository are the members a hostile file in
that repository could talk into something. They are not the member that
can merge it. `ship` does mechanical work with no judgement in it, so
there is nothing in its turn for a repository to argue with.

## What it cannot do, and why nobody else does it either

The crew stops being fully autonomous at exactly one place, and it is
worth knowing before you start: **merging is a decision, not a step.**
Every shipped system in this space stops there on purpose. GitHub's own
cloud agent "cannot approve or merge a pull request". Anthropic's GitHub
Action does not open pull requests by itself. Devin, the most autonomous
product on the market, requires explicit approval for every deploy, and
its published numbers count pull requests that *humans* merged.

This crew will merge, because that is what it was asked to do, and the
setup keeps a pull request in front of every change so nothing lands
unread by `check`. If you want the industry's default instead, require one
approving review on the default branch: `ship` cannot approve its own pull
request — GitHub forbids it — so the crew will take every change to a
green pull request and stop, and merging becomes your one click.

Decide that once, at setup, and the crew's behaviour follows from it.

## Start with one, not four

Read this before you build a crew, because the measured evidence points
the other way and it is not close.

The only controlled comparison anyone has published — 260 configurations,
6 benchmarks, 5 architectures, matched compute
([*Nature Machine Intelligence* 8:1157–1172, 2026](https://doi.org/10.1038/s42256-026-01268-y))
— found **every** multi-agent architecture lost to a single agent on
SWE-bench Verified, from −2.1% to −14.9%. Its mechanism is a capability
ceiling: past about 45% single-agent accuracy, extra agents make things
worse, and coding sits above that line. Anthropic's own multi-agent post
says the same in words, and rules coding out by name: "most coding tasks
involve fewer truly parallelizable tasks than research".

So the default shape here is **one member**:

```toml
version = 1
instructions = "MISSION.md"

[routing]
lead = "solo"
tick_secs = 1800

[[members]]
name = "solo"
role = "crew"
workspace = "~/crew/solo"
model = "claude-opus-5"
description = "The whole crew, in one box. Plans, writes, reviews and ships."
grants = ["~/.config/gh"]
```

That is a group of one, and everything on this page still works: it wakes
itself when idle, it stops when there is nothing left, it asks you before
a new feature, and it is told it is alone rather than told to delegate to
colleagues it does not have. It is `openclaw`-shaped — one always-on
agent — with a boundary around it and a gate in front of you.

Add members when you want something a second agent **is**, not something
you hope it will do better:

- **A credential boundary.** The member that reads a repository full of
  someone else's text is not the member that can merge or deploy it. That
  is a mount, and no amount of prompting substitutes for it.
- **A context that has not read the code.** A reviewer that shares the
  author's context shares its blind spots. The same study that condemns
  multi-agent decomposition also measures verification failures as a top
  failure category, and finds central validation contains error
  amplification to 4.4× against 17.2× without it.
- **Work that really is independent** — two unrelated features, not two
  halves of one.

What the evidence does not support is splitting *one task* across agents
to make it come out better. The four-member crew below never does that:
`build` is one agent, one task, one context.

## Set it up

```sh
sh groups/crew/setup.sh
```

The wizard walks through the parts only you can do: four clones, the `gh`
login whose credential `ship` alone gets, and branch protection. It is
idempotent — stop it and run it again.

By hand, it is:

```sh
ln -s "$(pwd)/roles/crew"  ~/.config/wormhole/roles/crew
ln -s "$(pwd)/groups/crew" ~/.config/wormhole/groups/crew

for m in arch build check ship; do
  git clone git@github.com:you/proj.git ~/crew/$m
done
gh auth login
```

Each member needs its own **clone**. Not a `git worktree`: a worktree's
`.git` points back into the main checkout, which no member box can see, so
git inside would answer `fatal: not a git repository`.

## Run it

```sh
wormhole broker          # in its own terminal, first
wormhole group crew      # the four boxes, and the supervisor
```

The broker is not optional for this crew. Four always-on boxes sharing one
`~/.claude/.credentials.json` are four writers to a file that admits one:
the refresh token rotates, and whichever member loses the race logs the
crew out. With the broker the credential stays on the host and no box
holds one at all.

Then, once:

```sh
wormhole task crew "Read CONCEPT.md and start."
```

After that it runs itself. Every 30 minutes with nothing in flight, the
lead is woken and asked what is next — and "there is nothing left" is one
of the answers it is allowed to give.

## Watch it, and answer it

```sh
wormhole hall crew       # questions first, then the board and the inboxes
wormhole ps              # the four boxes, with their group
```

When it needs you:

```
waiting on you:
  q3  from arch
    Add billing to the concept, or keep this release read-only?
    answer: wormhole answer crew q3 "…"
```

```sh
wormhole answer crew q3 "Keep it read-only. Billing is next quarter."
```

Nothing is spinning while you decide. The member that asked stopped
existing; your answer is what brings it back, with its own question
repeated inside.

## What it asks about

From `groups/crew/MISSION.md`, which every member is given:

- a new feature — anything the concept does not already ask for;
- a change that is expensive to undo: a migration, a public interface,
  deleting anything;
- spending real money or touching production beyond the defined release;
- a contradiction in the project's own documents that it would have to
  resolve by choosing.

And what it never does: push to the default branch, merge its own work,
rewrite published history, or make a test pass by weakening it.

Change that file to change the crew. It is read at every turn by every
member, and it is the shortest path to a crew that behaves differently.

## What it costs

Four Opus-class members, woken every half hour, is real money. The two
numbers that control it are on the roster: `tick_secs` (raise it, or take
it out to make the crew answer only you) and each member's `model`.

`wormhole usage` shows what is left of the account's windows. A crew that
runs out mid-task does not lose the task — the member keeps the message,
waits, and tries again when the window reopens.

## Known limits

- **A description is a claim.** Routing trusts what the roster says each
  member is good at. A wrong description is a misroute that looks like a
  stuck task.
- **Every member can push.** They share your ssh key, so branch
  protection, not wormhole, is what keeps the default branch safe. The
  split wormhole does enforce is the merge and deploy credential.
- **No cap on one turn.** A member with a hard task can spend a long time
  on it. The account's usage window is the only ceiling today.
- **The lead's session only grows.** It resumes one Claude Code session
  across every turn, so its plan survives — and over weeks of running,
  that session is compacted repeatedly and its early reasoning is gone.
  The board and the result files are the crew's durable memory; the
  session is not.
- **An unanswered question stops the crew.** That is deliberate, and it
  means a crew left alone with an open question waits indefinitely.
  `wormhole hall` is where you find out.
