# The `## Workflow` section of CLAUDE.md

The per-project settings every ticket-flow skill reads, field by field, with
examples.

> Up to date as of 2026-12-30 (ticket-flow 0.21.0).

`setup-project` writes this section; you can also edit it by hand. Its first
line under the heading is a template marker, `<!-- ticket-flow workflow: 10 -->`:
the update band offers to run `setup-project` when a project's marker is
missing or lower than the plugin's (see
[skills.md](skills.md#update-band)). The number only moves when the template
changes in a way existing projects should pick up. Skills read
it by meaning, not by exact wording, so it can live in your own words and
language. Fields that do not apply are left out, never left as placeholders.

## Fields

| Field | Read by | Default without it |
|---|---|---|
| Tracker: GitHub issues of `owner/repo`, or Linear team / project | all | GitHub issues of the current repository |
| Board: GitHub Project `owner #n`, and its status options mapped to *to do*, *in progress*, *to validate*, *blocked*, *done*; extra fields to fill (e.g. Phase); the `move-card` command that moves a card | write-ticket, deliver-ticket, run-epic | no board |
| Mandatory labels beyond the standard ones | write-ticket | standard set only |
| Execution: computer, cloud or both; what gets the `local` label; threads at once in a Claude Project; whether a merge from the cloud waits for your agreement; what a fresh machine needs | all | computer; in a cloud session: 3 threads, each merge asked |
| Worktree and branch convention | deliver-ticket, run-epic (agent prompt) | `../<repo>-<N>`, branch from the ticket |
| Verify commands, in order | deliver-ticket, run-epic, write-ticket ("done when") | inferred from `package.json` / `pyproject.toml` |
| Browser check rule | deliver-ticket, run-epic | Chrome, then Playwright, else NOT DONE |
| Review rule | deliver-ticket, run-epic | one `reviewer` run: security mode when `sécurité` or a sensitive area, challenge mode on a `challenger` ticket, none on docs only; HIGH/MEDIUM in scope block |
| Merge flow (PR to main / PR to `dev` then release / local `--no-ff`) | deliver-ticket, run-epic | what git history suggests |
| Max parallel agents (this project) | run-epic | 3 |
| Exclusive resources (never two at once) | deliver-ticket, run-epic | none |
| The user's own ports and processes agents must never touch or stop (`setup-project` asks, « none » is a valid answer) | deliver-ticket, run-epic | none protected; agents still stop only processes they started |
| Small changes: what may skip the ticket (one or two lines asked by the user, no new behaviour, no sensitive area; done by the session itself, orchestrator included, with verify, a commit saying why and the usual merge flow) | deliver-ticket, run-epic | that same rule |
| Code rules: always the no-duplication rule (reuse an existing component, function or style before writing one, reuse X when asked for "like X", improve rather than rewrite, restate it in every sub-agent brief), plus the project's own (language, commit convention, framework pattern) | deliver-ticket, run-epic (agent prompt) | the no-duplication rule |
| Project delivery skill, if any | deliver-ticket (defers to it), run-epic | `deliver-ticket` |
| Docs location and rule | project-docs | `docs/`, same-commit rule |

One setting lives outside the project, in your global `~/.claude/CLAUDE.md`,
because every session of the machine draws on the same usage window: « Agents
en parallèle sur la machine : M ». `run-epic` counts the agents of every live
run in `~/.claude/ticket-flow/runs/` against it (M = the project's cap when
absent) and turns on its economy mode while another run is live.

## Example: GitHub issues and a Projects board

```markdown
## Workflow

### Tickets
- Tracking: GitHub issues of acme/shop.
- Board: GitHub Project acme #3 "Shop". Statuses: to do=`Todo`,
  in progress=`In Progress`, to validate=`In Review`, blocked=`Blocked`,
  done=`Done`. Fields to fill: none.
- Moving a card: `.claude/scripts/move-card --repo acme/shop --project 3 <N> "<option>"`
  (about 2 GraphQL points whatever the board size); never `gh project item-list`
  to find a card.
- Quota: everything with a REST endpoint goes through `gh api repos/<owner>/<repo>/...`
  (issues, comments, closing, labels, PRs and `pulls/N/merge`, sub-issues,
  `blocked_by`), never `gh issue` / `gh pr` (GraphQL, shared quota); only
  `move-card` uses GraphQL. On a rate-limit error: read `gh api rate_limit`,
  wait for the reset, do not loop.
- Tickets are written with the `write-ticket` skill.
- Mandatory labels: a type, `model:opus|sonnet`, `effort:medium|high`
  (nothing else), `taille:S|M` (no L: split).
- An epic carries the `epic` label; its children are sub-issues; blockers are
  "blocked by" links, not prose.

### Execution
- Mode: both. A cloud session is recognised by `CLAUDE_CODE_REMOTE=true` and
  follows `cloud.md` of the `deliver-ticket` skill.
- Label `local`, done on the computer: anything that needs the label printer.
- In a Claude Project: one thread per ticket, **3 threads at once at most**.
- Merging from the cloud: only after my agreement on the PR.
- Fresh machine: `npm ci`. Variables to set in the cloud environment (names
  only): `STRIPE_TEST_KEY`.

### Environment
- Setup: `mise trust && mise install && mise run setup`.
- Secrets: Doppler, project `shop`, configs `dev_shop` (local) and `prd_shop`
  (deploy). No `.env` is committed and no secret value goes into a commit, a log
  or the chat. Run with secrets: `doppler run -- <cmd>` (or `mise run dev`).
- CI: the only GitHub secret is `DOPPLER_TOKEN` (read-only, one config).

This block exists only when the project chose mise and/or Doppler.

### Delivering a ticket
- Worktree: `git worktree add ../shop-<N> -b feat/<N>-<slug>`.
- Verify: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`.
- Browser (UI): Chrome first; Playwright if Chrome is closed or fails 2-3
  times; otherwise write "browser test NOT DONE" and why.
- Review: the `reviewer` agent (one run, security mode) before the merge when the ticket carries
  `sécurité` or the diff touches a sensitive area (auth, user data, untrusted
  input, secrets, SQL, shell, HTML rendering, dependencies, CI and deploy);
  a docs, comments, tests or styles only diff gets no review; HIGH/MEDIUM in
  scope block; out-of-scope findings go to triage. A `challenger` ticket adds
  the challenge mode to the same run; its BLOCKING blocks the merge.
  Only a BLOCKING or MEDIUM-or-higher finding triggers a fix round (two rounds
  at most); LOW findings and réserves go to the « à trier » list.
- Merge: PR to `main`, merge commit, after green CI.
- Closing: tick "done when" boxes as you go, comment what was checked, close
  it yourself when every box is ticked (`Closes #N` does nothing when the merge
  does not target the default branch); only a human check left → to validate;
  code left → a follow-up ticket, never a ticket left open.
- Tickets born from a delivery
  ([rule](tickets-and-labels.md#tickets-born-from-a-delivery)): created without
  asking only follow-ups, a confirmed HIGH security finding out of scope and a
  blocker of a named epic box; the rest is a « à trier » list, never created
  without your yes. A small defect in a file already changed is fixed in place.

### Code
- No duplication, whenever possible: before writing something, look for an
  existing component, function or style that does it and reuse it. "Like X"
  means reuse X (extract a shared component if needed), not a copy. Improve a
  working component rather than rewrite it. Every sub-agent brief states this
  rule.
- Code and comments in English, commits in Conventional Commits.

### Small changes
- A change I ask for, one or two lines, with no new behaviour and no
  sensitive area (auth, user data, secrets, SQL, shell, HTML rendering), skips
  the ticket: the session does it itself, orchestrator included (short
  branch, verify, commit saying why, usual merge). No review
  outside sensitive areas.
- Anything larger (several files, a behaviour change, a doubt) → a ticket.

### Epics
- Run with `run-epic`, in waves, **2 agents in parallel at most** (CI runs on
  this machine).
- Never two at once: `npm run e2e` (shared database).
- Never touch or stop my own ports: 3000 (dev server), 5432 (database). An
  agent gives its test servers a port of its own.

### Documentation
- Docs live in `docs/` and follow `project-docs`; a change that makes a doc
  wrong updates it in the same commit.
```

## Example: Linear

```markdown
### Tickets
- Tracking: Linear, team `ABC`, project "Mobile".
- Labels: a type (`Bug`, `Feature`, `Improvement`), a model (group
  `Modèle IA`: `Opus` / `Sonnet`), an effort (group `Effort`:
  `Medium` / `High`), a size (group `Taille`: `S` / `M`).
- An epic is a parent issue (children carry `parentId`) or a Linear project.
- Statuses: Todo → In Progress → Testing → Done; Blocked when stuck.
```

## Coexisting with existing sections

If `CLAUDE.md` already has sections about git, the tracker or verification,
`setup-project` keeps them as the reference and writes in `## Workflow` only
what they do not already say, pointing to them. Run `setup-project` again to
bring the section up to date; it shows the diff and does not commit.
