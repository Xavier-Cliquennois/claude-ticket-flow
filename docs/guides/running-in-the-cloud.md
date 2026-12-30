# Running in the cloud

How tickets run in a Claude Code cloud session or in a Claude Project, what
changes compared with your computer, and which tickets stay on it.

> Up to date as of 2026-12-30 (ticket-flow 0.21.0).

## Where tickets can run

| Where | Skill | How tickets run |
|---|---|---|
| Your computer | `deliver-ticket`, `run-epic` | one worktree per ticket, background agents, the board |
| One cloud session | `deliver-ticket` | the session's own clone, one ticket |
| One cloud session | `run-epic` | background agents on one small machine, 1 or 2 at once |
| A Claude Project | `run-epic` in the project conversation | one thread per ticket, each with its own machine |

The skills find out where they run (`CLAUDE_CODE_REMOTE` is `true` only in a cloud
session) and read the cloud rules only there. Nothing changes on your computer. A
session on your computer that you drive from your phone is a local one.

## Set it up once

1. Add the plugin to your claude.ai account: claude.ai/customize/plugins, **Add**,
   **Add marketplace**, `Xavier-Cliquennois/claude-ticket-flow`, then
   `ticket-flow`. Plugins installed on your computer are not loaded in the cloud.
2. On your computer, run `/ticket-flow:setup-project` in the project and answer
   « dans le cloud » or « les deux ». It creates the `local` and `statut:*`
   labels and writes the `### Exécution` block of `CLAUDE.md`.
3. Push that `CLAUDE.md` to the default branch: a cloud session reads it there.
4. If the project needs tools or secrets, put the install command in the setup
   script of the cloud environment and the secrets in its variables.

## What changes in a cloud session

| Point | Your computer | Cloud |
|---|---|---|
| Work folder | a worktree | the session's clone, on the ticket's branch |
| State of a ticket | a card on the board | a `statut:*` label |
| GitHub | REST, GraphQL for the board | REST only: GraphQL is refused |
| Pull request | as the project says | never a draft (making one ready needs GraphQL) |
| Browser check | Chrome, then Playwright | Playwright |
| Branch after the merge | deleted | stays, and is listed for you |
| Unfinished work | on your disk | pushed at each green commit, or it can be lost |

GitHub can delete merged branches for you: repository settings, « Automatically
delete head branches ».

Every merge from the cloud waits for your agreement on the PR, unless the
`### Exécution` block of `CLAUDE.md` says otherwise. It always goes through a PR.

A project with a board keeps it. A ticket closed in the cloud says which card to
move, and the next `run-epic` on your computer moves it. When tickets run in both
places, sessions on your computer keep the `statut:*` labels up to date too, so
that two sessions never take the same ticket.

## Tickets that stay on your computer

A ticket gets the `local` label when it needs something the cloud lacks: a graphics
card, a phone or a board plugged in, data kept out of git, your home network. A
slow build is not a reason: Rust, Node, Python and Docker work in the cloud.
`write-ticket` sets the label from the rule in `CLAUDE.md`, and a cloud session
refuses to start such a ticket.

## An epic in a Claude Project

In the project conversation, ask « lance l'épic #42 ».

```mermaid
sequenceDiagram
  participant U as You
  participant C as Coordinator
  participant T as Thread of a ticket
  C->>U: plan (waves, where each ticket runs, merge order)
  U-->>C: go
  loop while tickets remain
    C->>T: start (one ticket, model, effort, base)
    T->>T: build, verify, review if the diff calls for it
    T-->>C: READY TO MERGE (reviewed SHA, PR)
    C->>U: PR to approve (unless CLAUDE.md says not to ask)
    U-->>C: agreed
    C->>T: merge this SHA (one merge at a time)
    T-->>C: MERGED
    C->>C: check on GitHub, update the epic, start what is unblocked
  end
```

The order, the size gate, the review rule and the serialized merges are those of
[running an epic](running-an-epic.md). What watches a shared machine goes away,
since each thread has its own: disk, memory, ports, worktree cleanup. The
« Effort » table is not filled either: see the usage page of the project.

`local` tickets run in a thread on your computer only if you agree, and if the
folder is available through Remote Control. Otherwise they are parked, and you
run them there with `deliver-ticket`.

## Limits

- The number of threads at once is a rule the coordinator follows. The platform
  does not enforce it.
- Threads and local agents draw on the same usage limits.
- The documented cloud machine (about 4 processors, 16 GB of memory, 30 GB of
  disk) lists no graphics card: do not count on one.
- What the coordinator can load is not documented. If it does not know `run-epic`,
  start the threads yourself, one per ticket, in the order of the waves: « livre
  le ticket #42 en mode fil ».
- The coordinator sees what threads report, not each of their steps. A thread that
  waits for you shows it in the project, not always in the conversation.
