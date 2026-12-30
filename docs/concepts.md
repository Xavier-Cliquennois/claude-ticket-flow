# Concepts

What the ticket-flow method is, and why each of its rules exists.

> Up to date as of 2026-12-30 (ticket-flow 0.21.0).

## The idea in one paragraph

Work is written down as tickets before it is done. Each ticket is small enough
for one Claude Code agent to deliver in one session, and says how anyone can
check it is done. Related tickets form an epic. One orchestrator session runs
an epic by handing each ticket to a background agent, a few at a time, and
merges their work one by one after a review where the diff is sensitive (a security review, plus a
challenge that re-checks the work on the tickets that need one, in one agent run). Documentation moves with
the code. The project's `CLAUDE.md` holds the few settings that differ from one
project to another; everything else is the same everywhere.

```mermaid
stateDiagram-v2
  [*] --> Written: write-ticket
  Written --> Split: too big for one agent
  Split --> Written: smaller tickets in an epic
  Written --> InProgress: run-epic launches an agent
  InProgress --> Review: agent reports READY TO MERGE
  Review --> InProgress: BLOCKING findings
  Review --> Merged: OK
  InProgress --> Parked: blocked or needs a human
  Merged --> ToValidate: a human check remains
  Merged --> Done: every box ticked
  ToValidate --> Done
  Done --> [*]
```

## The rules, and why

### A ticket fits one agent

An agent whose context fills up gets slower, more expensive and less precise,
and Claude Code cannot make a subagent compact itself at a chosen threshold.
So the lever is upstream: the ticket. `write-ticket` scores every ticket
(files touched, responsibilities, checklist length, human time, open decisions,
exploration needed) and splits anything above size M. There is no size L.

Splitting follows a fixed order of preference: decide first, investigate
first, vertical slices, layers only when one is a prerequisite, then mechanical
bulk by area. See [tickets-and-labels.md](reference/tickets-and-labels.md).

### "Done when" is checkable by someone else

Each ticket ends with a checklist whose boxes another person (or agent) can
verify without asking the author: a command, a number, a browser recipe. No
"clean", no "works well". Boxes are ticked as work progresses, and a ticket is
closed only when every box is honestly ticked. A parent never closes just
because its children did.

After the merge, a ticket ends in one of three ways: every box ticked →
closed (by hand: GitHub only auto-closes on a merge into the default branch);
only a human check left (a visual, a measurement on a device) → open in
« to validate »; code or tests left → closed on what was delivered, with the
rest moved to a follow-up ticket. An open ticket with a merged PR therefore
always means « only a check is left ».

### A model and an effort label on every ticket

`model:sonnet` by default: when a command proves the ticket is done (tests,
parity, a script). `model:opus` when the agent has to make a product or
architecture choice the ticket does not settle, or when the result is judged rather than measured
(design, an investigation, a diagnosis, concurrency, a data migration). A
Sonnet agent that gets stuck is re-launched once on Opus.
Fable is not used by the workflow: a costly choice stays `model:opus`, with
`effort:high` and a `challenger` where a false « done » would be plausible.

`effort:medium` for most tickets, `effort:high` when correctness matters
more than time and the checks would not show it, always with `model:opus`; there is no other level. `run-epic` launches each agent on
the model and the effort its ticket names. How to choose:
[tickets-and-labels.md](reference/tickets-and-labels.md#choosing-the-model-the-effort-and-the-challenger).

### Waves, and a cap on parallel agents

Agents running at once share one machine (dev servers, test runners, sometimes
the CI runner) and one repository. Two rules keep them out of each other's way:

- **a cap**: at most N agents run at once (N is set per project, 3 by default),
  and every run of the machine registers its agents in
  `~/.claude/ticket-flow/runs/`, so two sessions share one cap (« Agents en
  parallèle sur la machine », N by default) and both switch to an economy
  mode: half the agents, one Opus ticket agent at a time;
- **no file overlap within a wave**: two tickets touching the same files never
  run together. That is why every ticket lists the files it will probably touch.

A freed slot is refilled at once with the next unblocked ticket.

### The orchestrator never blocks on a question

A modal question asked while agents run stops the orchestrator from refilling
slots, sometimes for hours. The orchestrator writes its question as plain text,
parks what depends on it and keeps the other slots busy.

### The orchestrator keeps its own context small

It never reads diffs, logs or code. Agents send a fixed 25-line report; the
orchestrator decides from that, sums it up in one line and keeps the run's
state in the epic body, the board and the effort file. Every call re-reads the
whole context, for the orchestrator as for the agents: an agent over 150 000
tokens gets a fresh `t<N>b` for a rebase or a resume rather than a message,
and agents read files by excerpts and filter test output to the failures.

### One review run gates sensitive merges

Agents stop before their final merge and report READY TO MERGE. When the
ticket carries `sécurité` or the diff touches a sensitive area (auth, user
data, untrusted input, secrets, SQL, shell, HTML rendering, dependencies,
CI and deploy), the orchestrator runs the read-only `reviewer`
agent (security mode) on the branch. A diff of docs, comments, tests or styles only goes
without it.
HIGH or MEDIUM findings in scope block the merge and go back to the agent;
findings outside the ticket's scope do not block and go to triage. LOW findings
and réserves never send a ticket back. A re-review happens only after a MEDIUM-or-higher security finding
was fixed, and two rounds at most (a measured epic found nothing new in any
of its re-passes).

### A challenge on the tickets that need one

A delivery agent proves its own « done when » boxes. On a ticket labelled
`challenger`, the orchestrator does not take its word: the `challenge` mode of
the same `reviewer` run re-proves each box, re-runs the project's checks once
and verifies the tests would fail without the change. The label goes only on
a ticket with no security review where a false « done » is plausible and
costly: a box proved by a judgment, `model:opus` changing code behaviour, a
data migration, concurrency, a public API. A `sécurité` ticket gets it only on
request. Never on docs, tests only, a config value or a rename.

### An epic must be able to end

A delivery and its review reveal more than the run can close. Only follow-ups,
a confirmed HIGH security finding and a blocker of a named epic box become
tickets on their own; the rest is a list you pick from. A small defect in a
file already changed is fixed in place, and a family of defects gets one audit
ticket instead of a cascade. See
[tickets born from a delivery](reference/tickets-and-labels.md#tickets-born-from-a-delivery).

### One merge at a time

Merges are serialized across the whole epic, so each one lands on a branch
that already contains the previous one.

### The same method on your computer and in the cloud

A cloud session has its own machine and its own clone, no access to GitHub
Projects boards and no Chrome of yours. The method does not change, only the
means do: a branch instead of a worktree, `statut:*` labels instead of cards,
Playwright instead of Chrome. The skills check where they run and read the cloud
rules only there, so a local session costs and does exactly what it did before.
A ticket that needs your computer carries the `local` label. See
[running in the cloud](guides/running-in-the-cloud.md).

### The browser check is never silently skipped

UI changes are checked in a browser: Chrome through the Claude in Chrome
extension first (the user's real session), Playwright if Chrome is closed or
fails two or three times, and otherwise the report says "browser test NOT DONE"
and why. It is never replaced by a `curl` without saying so.

### Docs move with the code

A change that makes a doc wrong updates it in the same commit. Docs describe
what is, not history. Flows are Mermaid diagrams kept in the text, spatial
things are hand-written SVG readable in light and dark themes. A hook reminds
Claude of this before every `git commit`.

### Per-project settings live in CLAUDE.md

The tracker, the board's status names, extra labels, verify commands, merge
flow and the parallel cap differ between projects. `setup-project` writes them
once into a `## Workflow` section of `CLAUDE.md`; every skill reads it. See
[workflow-section.md](reference/workflow-section.md).
