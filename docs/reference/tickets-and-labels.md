# Tickets, labels and the size gate

The ticket and epic templates, the standard labels, and how `write-ticket`
decides a ticket is too big and splits it.

> Up to date as of 2026-12-30 (ticket-flow 0.21.0).

## The size gate

A ticket must be deliverable by one agent in one session without its context
filling up. `write-ticket` scores every ticket on seven signals:

| Signal | S | M | Too big → split |
|---|---|---|---|
| Files touched (excluding tests, i18n) | 1–3 | 4–8 | > 8 |
| Responsibilities (model, API, UI, migration, infra…) | 1 | 1–2 linked | ≥ 3 |
| "Done when" boxes | ≤ 3 | ≤ 6 | > 6 |
| Human time | < ½ day | ≤ 1 day | > 1 day |
| Open product / architecture decisions | 0 | 0 (decided in the ticket) | any undecided |
| Exploration needed before coding | none | one known area | "find out where/why" |
| Code to read + code to write (lines, tests included) | < 800 | ≤ 2 000 | > 2 000 |

Any signal in the last column means split. There is no size L.

The last row is the cost signal. An agent re-reads its whole context at every
tool call, so its cost is about its mean context times its number of calls:
an agent of 120 calls costs about 1.6 times two agents of 60. Measured on a
real epic: about 30 calls plus 25 per 1 000 lines written, and past 80 calls
the context goes over 200 000 tokens. The epic's effort file (calls and lines
added per ticket) recalibrates the row.

### How tickets are split, in order of preference

1. **Decide first**: undecided questions become a short `model:opus` / `effort:medium` ticket
   whose "done when" is the decision written into the epic.
2. **Investigate first**: "find out why" becomes its own ticket ending with a
   measurement or a diagnosis, not a fix.
3. **Vertical slices**: each piece delivers something testable end to end (one
   screen, its route, its data), rather than all the API then all the UI.
4. **By layer**, only when a layer is a prerequisite (a migration others need).
5. **Mechanical bulk** (a rename across 40 files, an i18n sweep): one
   `model:sonnet` ticket per area, files listed.
6. **A port** (one language to another, at parity): one ticket per module and
   its tests; the first one `model:opus` when it sets the patterns the others
   copy, the others `model:sonnet` with a parity command as a box.

Each piece must pass the gate on its own; the pieces become sub-issues of an
epic.

## Labels

Created by `setup-project` (only after you agree), idempotently; your existing
labels are never renamed or recolored.

| Label | Meaning |
|---|---|
| `model:sonnet` | The default: a command proves the ticket is done (tests, parity, a script) |
| `model:opus` | Design, investigation or diagnosis with no test that reproduces the problem, concurrency, the design of a security mechanism, a data migration: a result judged rather than measured |
| `effort:medium` | The agent runs at effort `medium`: most tickets |
| `effort:high` | Correctness the checks would not show: a `sécurité` ticket that designs or changes a mechanism, data migration, concurrency, public API, a bug already missed once (the agent runs at `high`) |
| `challenger` | Before the merge, the challenge mode of the `reviewer` agent re-proves the "done when" boxes instead of trusting the delivery report. Only on a ticket with no security review where a false "done" is plausible and costly: a box proved by a judgment, `model:opus` changing code behaviour, data migration, concurrency, public API. A `sécurité` ticket gets it only on request. Never on docs, tests only, config values, renames, or a `taille:S` ticket whose boxes are all commands |
| `epic` | Parent of a wave of sub-issues (optional in Linear) |
| `taille:S` | Under half a human day, 1-3 files |
| `taille:M` | One human day at most, one responsibility |
| `sécurité` | Touches auth, another user's data, untrusted input or secrets |
| `local` | Must run on your computer: graphics card, device, data kept out of git (only in a project that also runs in the cloud) |
| `statut:en-cours`, `statut:a-valider`, `statut:bloque` | State of a ticket delivered from the cloud, where boards are out of reach; no such label means to do, or done once closed (only in a project that runs in the cloud) |

Plus a type label (`bug`, `feature`, …; GitHub's defaults are reused) and any
project-specific taxonomy you already have, which is kept and documented.
Every ticket has exactly one model label and one effort label. In Linear,
the same labels live in a "Modèle IA" group (Opus / Sonnet), an
"Effort" group (Medium / High) and a "Taille" group. The next section says
how to choose them.

## Choosing the model, the effort and the challenger

`write-ticket` sets these labels when it writes the ticket; `run-epic`
checks them in its pre-flight and adds what is missing. Each agent then runs
exactly on what its ticket says.

### Model: one question

```mermaid
flowchart TD
  Q1{"Can a command prove<br/>the ticket is done?"}
  Q1 -->|yes| S["model:sonnet"]
  Q1 -->|no| O["model:opus"]
```

| Model | For | Examples |
|---|---|---|
| `model:sonnet` (Claude Sonnet 5.6) | Every box that is not a human check is proved by a command, and the ticket says what result is expected; small implementation choices are fine | A port at parity, tests to write, a bounded change, a rename across an area, a11y/i18n/style fixes checked in the DOM, a bug a test reproduces every time |
| `model:opus` (Claude Opus 5.6) | The agent makes a product or architecture choice the ticket leaves open, or the result is judged rather than measured | A design or product choice, an investigation, a diagnosis with no reproducing test, a concurrency bug, a security mechanism to design, a data migration |

Sonnet costs half of Opus for every token, and a wrong turn on a ticket with a
clear oracle shows up as a red check. In doubt, ask « which box would a
command not catch? »: none → `model:sonnet`. A `sécurité` ticket that ports
or tests an existing mechanism without changing it is `model:sonnet`: its
security review runs on Opus anyway.

**Moving up**: a `model:sonnet` agent that reports BLOQUÉ on a technical
difficulty, or whose verify commands stay red, is re-launched once on Opus in
its worktree, and the ticket's label becomes `model:opus`.

Fable is never used by the workflow, for the delivery agents as for the
reviews. A costly or hard-to-check choice stays `model:opus`, with
`effort:high`, and a `challenger` where a false « done » would be plausible. A
legacy `model:fable` label on an old ticket is read as `model:opus`.

### Effort: two levels only

| Effort | The agent runs at | For |
|---|---|---|
| `effort:medium` | effort `medium` | Most tickets |
| `effort:high` | effort `high` | Correctness matters more than time and the checks would not show it: a `sécurité` ticket that designs or changes a mechanism, data migration, concurrency, a public API or contract, a bug already missed once |

The label is the exact effort passed to the agent, whatever the model: no
other level is ever used. High effort means more thinking, and the thinking
stays in the agent's context for the rest of its run, paid again at every
call.

**Raise the model before the effort**: a `model:sonnet` ticket stays at
`effort:medium`; too hard for it, it becomes `model:opus` / `effort:medium`,
and a ticket that calls for `effort:high` is `model:opus`. On version 5.6,
Opus at medium (56 %) scores above Sonnet at its highest effort (52 %) on
FrontierCode, the coding benchmark of
[Anthropic's announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6).

### Reviews: only where they can catch something

Both reviews are modes of ONE `reviewer` agent run at effort `high`, so a ticket that needs both pays for one context load and one run of the checks. The rule is applied
twice: by `write-ticket` from what the ticket will change, and before the
merge from the real diff (`git diff --name-only <base>...<head>`), which
wins.

```mermaid
flowchart TD
  D{"Diff only docs, comments, tests,<br/>styles, wording or a rename?"}
  D -->|yes| N["no review<br/>(merge comment says why)"]
  D -->|no| S{"sécurité label or a<br/>sensitive area touched?"}
  S -->|yes| SR["reviewer: security mode"]
  S -->|no| NS["no security review"]
  SR --> C{"challenger label<br/>(on request)?"}
  NS --> C
  C -->|yes| CH["add challenge mode<br/>to the same run"]
```

**Security mode** runs when the ticket carries `sécurité` or the diff
touches a sensitive area: auth, sessions, permissions; user data and its
storage (models, migrations, SQL); a parser of untrusted input (routes,
forms, uploads, webhooks); secrets, env and credential config; shell or
subprocess calls; HTML rendering or templates; dependencies; CI, deploy,
infra; hooks and scripts that run commands. A project lists its own
sensitive paths in the « Revue » line of its `CLAUDE.md`; that list wins. In
doubt, it runs.

**Challenge mode** (`challenger` label): a delivery agent proves its own "done
when" boxes; the challenge mode checks them again before the merge, without
trusting the report: it re-proves each box, re-runs the `CLAUDE.md` checks
once, and verifies each test would fail without the change. It is not the
default of a sensitive ticket: a measured epic found real flaws (a deleted
account keeping club rights, a forgeable consent marker, a purge undone by the
next import) with the security mode, and mostly bookkeeping with the
challenge. Size and effort are not risk. Add the label only to a ticket with
NO security review, where a false "done" is plausible and costly:
- a box proved by a judgment rather than a command result: a diagnosis, a
  bug "fixed" with no test that reproduces it, a performance claim;
- `model:opus` on a ticket that changes code behaviour;
- a data migration with no security review, concurrency, a public API or
  contract.

A `sécurité` ticket gets the label only when you ask. Never on a
`documentation` ticket, a change of docs, comments, tests only, a config value,
a rename or wording, a `taille:S` ticket whose boxes are all commands, or a
`manuel` ticket. A box that needs a human eye does not call for it: the
challenge cannot tick it either. `run-epic` adds the label where the rule
calls for it (never on a `sécurité` ticket on its own) and never removes one;
a docs-only diff skips it at merge time anyway, unless you asked for it. A
`sécurité` ticket whose diff touches code never skips the security mode.

### Who runs on what

| Agent | Model | Effort | When |
|---|---|---|---|
| Delivery agent `t<N>` | the ticket's model label | the ticket's effort label | every ticket |
| `reviewer` (`rev-<N>`) | Opus, never Fable; Sonnet only for a `model:sonnet` ticket reviewed in challenge mode alone | `high` | before the merge: security mode when the ticket carries `sécurité` or the diff touches a sensitive area, challenge mode on a `challenger` ticket whose diff is not docs/tests only, both in one run on the same commit |

No agent is ever on Fable. The challenge mode checks the work against the
ticket's criteria, it does not redo the ticket's decisions. Rounds are kept
few, because each pass costs tokens and, in the measured epic, no re-pass
found anything new:
- Only a BLOCKING, or a security finding rated MEDIUM or higher inside the
  diff, sends a ticket back to its agent. A LOW or a reservation never does:
  it joins the « à trier » list
  ([tickets born from a delivery](#tickets-born-from-a-delivery)).
- In the fix message the orchestrator asks, for each finding, the commit that
  fixes it and the test or command that fails without it. With that proof for
  every finding, a challenge BLOCKING needs no new review.
- The reviewer runs again only after a MEDIUM-or-higher security fix, in
  security mode alone and in delta mode (the commits since its head). Never
  after a LOW, a reservation or an OK, never in challenge mode, and not for a
  fix that only touches docs, comments or tests.
- Two rounds at most: a second round that still needs a fix parks the ticket
  and tells you.
- A box the challenge could not prove is never ticked.

## Templates

The templates are in French, the language of the author's projects. Claude
translates the headings when your project writes tickets in another language;
the English meaning is given here.

### Child ticket

| Heading | Meaning |
|---|---|
| `## Contexte` | Where it comes from: origin ticket, date, measured finding or screenshot; « Créé par : @login », the person to contact when something is unclear |
| `## Ce qu'on veut` | The expected outcome in one or two sentences; decisions already made |
| `## Fichiers probablement touchés` | Files likely touched, one line each (used to build waves) |
| `## Fini quand` | "Done when": a checklist checkable by someone else |
| `## Comment vérifier` | How to check: numbered steps, URL, action, expected result, 0 console errors |
| `## Hors périmètre` | Out of scope, and where it is tracked |
| `## Qui valide` | Who validates: the person who looks for visual work, an automated test where possible |

The "done when" list always includes the project's verify commands, the
browser check for UI work, and "docs up to date (or: no doc concerned)".
Security-sensitive tickets add "security review (`reviewer`) with no HIGH/MEDIUM
finding". A box needing a human eye says so, so an unattended run does not
wait on it.

Titles state the finding or the outcome, with numbers when there are some,
never "Improve X".

### Epic

| Heading | Meaning |
|---|---|
| `## Pourquoi cet épic` | The problem and the number or user outcome that will say it is reached; « Créé par : @login » |
| `## Vagues` | Table (wave, tickets with model, waits for, why, status), critical path, a Mermaid graph of the blocked-by links and the legend 🟡 🧪 ✅ ⛔; same files never in one wave. `run-epic` fills the status as it runs |
| `## Hors de l'épic, exprès` | Deliberately out of the epic |
| `## Fini quand` | The epic's own criteria, not "all children closed" |

The children are not listed in the body: they are the epic's sub-issues, shown
by GitHub or Linear under the epic.

## Tickets born from a delivery

Deliveries and reviews reveal more than a run can close. With one ticket per
item, an epic ends with more tickets than it started with: in two measured
projects, at least 40 % of recent tickets were born from a delivery, one epic
grew from 8 to 43 tickets, and security tickets revealed two to six times more
tickets than the others. `write-ticket` §8 is the single rule, and
`deliver-ticket`, `run-epic` and the reviews point to it.

```mermaid
flowchart TD
  I["item: revealed need or review finding"] --> S{"small defect seen while building,<br/>in a file the ticket changes?"}
  S -->|yes| F["fixed in place"]
  S -->|no| B{"HIGH and confirmed,<br/>or blocks a named box?"}
  B -->|HIGH, blocks nothing| O["ticket outside the epic,<br/>not launched"]
  B -->|blocker| E["ticket in the epic"]
  B -->|neither| L["à trier list:<br/>you pick"]
```

| Created without asking | Where it goes |
|---|---|
| a follow-up « suite de #N » (unticked boxes of a merged ticket) | the epic, launched only if the epic cannot close without it |
| a security finding rated HIGH and CONFIRMÉ, outside the ticket's scope | `sécurité` ticket, you are told at once; outside the epic unless it blocks it |
| a blocker: a named box of the epic's « Fini quand » cannot be ticked, or a planned ticket cannot be delivered, without it | the epic |

- **Everything else** (LOW, plausible, MEDIUM out of scope, reservation, need
  that blocks nothing) is one line of the « à trier » list: posted on the source
  ticket, grouped in the closing summary with a proposed action. Nothing is
  created from it without your yes. A plausible HIGH is also told to you at once.
- **One family, one audit**: at the second item sharing a root cause or defect
  pattern, or the second link of a chain (an item revealed by a ticket itself
  revealed), one « Auditer <famille> » ticket lists every occurrence and
  proposes the fix plan, instead of one ticket per item.
- **Group, then complete**: one ticket per area within the size gate; an open
  ticket nobody is delivering is completed before a new one is created.
- **Fix in place**: about 20 lines at most, in a file the ticket already
  changes, no new behaviour, contract, dependency or product decision, its own
  `fix` commit with a test, before the review.
- Each such ticket says « révélé par #N » or « suite de #N », which is how a
  chain is seen.

These rules do not make defects disappear: they leave you the decision and keep
one problem from being handled as ten tickets.

## Author and assignee

Every ticket and epic says who created it, in the body: « Créé par :
@login, le <date> », the person to contact when something is unclear. The
issue author is not enough: it does not say who relayed whose need, and
agents read the body. `deliver-ticket` asks that person, never guesses.

Before creating, `write-ticket` always asks who takes the ticket: you, someone
else, or nobody for now. It may have no name to suggest; the point is that
the question is never skipped. A split asks once (same person for all, ticket
by ticket, nobody).

Tickets `run-epic` creates while agents run cannot ask: they are « Créé par »
the user who launched the run, « via run-epic ». A follow-up keeps the
assignee of the ticket it continues; a revealed ticket stays unassigned and is
listed « à assigner » in the closing summary.

## Where tickets go

- **GitHub**: `POST repos/<owner>/<repo>/issues` through `gh api` (with `assignees` when someone takes it); sub-issue and blocked-by links over REST
  (`sub_issues`, `dependencies/blocked_by`, integer ids from `gh api .../issues/N --jq .id`).
- **GitHub Projects**: `gh project item-add` (idempotent: on an issue already
  on the board it returns the existing item, which is also how to find it),
  then `gh project item-edit` for Status and custom fields.
- **Linear**: `save_issue` through the Linear MCP, `parentId` for children,
  `relatedTo` for carve-outs.
