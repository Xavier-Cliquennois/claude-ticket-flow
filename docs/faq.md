# FAQ and troubleshooting

Common questions about ticket-flow, and what to do when something does not
work.

> Up to date as of 2026-12-30 (ticket-flow 0.21.0).

**Do I have to run `setup-project` in every project?**
Once per project, and again when its way of working changes. Without it the
skills still work on defaults (GitHub issues, 3 agents, standard template) but
guess more and ask more.

**Can I keep my own ticket template or labels?**
Yes. If `CLAUDE.md` describes a template, `write-ticket` uses it; the size gate,
the model and effort labels and the challenger rule still apply. Existing label taxonomies are kept.

**Why can't a subagent compact itself at 35 %?**
Claude Code does not expose that: a subagent cannot run `/compact`, and a mod
can only compact the main conversation. Automatic compaction does run inside
subagents at the engine's own threshold. ticket-flow keeps tickets small
instead, which keeps context low by construction.

**run-epic says it found no epic.**
Name one: `#N`, a Linear id, a Linear project, or a list of tickets. In Linear
an epic is a parent issue or a project; the `epic` label is optional.

**Agents report "browser test NOT DONE".**
Chrome was not reachable and Playwright was not available either. Open Chrome
with the Claude in Chrome extension (`/chrome`), or enable the `playwright`
plugin, then ask the orchestrator to re-run the check.

**In the cloud, the skills are missing or the board does not move.**
Plugins installed on your computer are not loaded in cloud sessions: add
ticket-flow to your claude.ai account. The board cannot be reached from there,
so look at the `statut:*` labels. See
[running in the cloud](guides/running-in-the-cloud.md).

**`gh project` commands fail.**
The `gh` token lacks the `project` scope: `gh auth refresh -s project`.

**The machine is slow or tests fail randomly during an epic.**
Lower the max parallel agents in `CLAUDE.md`, name heavy commands as exclusive
resources, and limit test workers in the verify commands.

**Which model and effort should a ticket get?**
Two questions. Can a command prove the ticket is done, with no product or
architecture choice left open (yes → `model:sonnet`, no → `model:opus`)? Fable
is never used. Then `effort:high`, on Opus, when correctness matters more than
time and the checks would not show it, else `effort:medium`. Details and
examples: [choosing the model, the effort and the
challenger](reference/tickets-and-labels.md#choosing-the-model-the-effort-and-the-challenger).

**Why did the challenger not run on my ticket?**
The challenge mode runs only on tickets labelled `challenger`, and never on a
diff of docs, comments or tests only. A `sécurité` ticket does not get the
label on its own: the security review already reads the diff. Size and effort
do not call for it either, only a false « done » that is plausible and costly
(a box proved by a judgment, risky code, with no security review). Add the
label by hand if you want it anyway, and say so for a docs-only ticket.

**Why did the security review not run?**
The ticket has no `sécurité` label and its diff touches no sensitive area
(auth, user data, untrusted input, secrets, SQL, shell, HTML rendering,
dependencies, CI and deploy). List your own sensitive paths in the « Revue »
line of your `CLAUDE.md` if the default list misses one.

**The review blocks the same ticket twice.**
`run-epic` parks it after two rounds, security or challenge. Read its findings: a box
that cannot be proved by a command may need rewriting, or a human check.

**The security review blocks the same ticket twice.**
`run-epic` parks it and tells you. Read the findings in the ticket comment;
either fix the design or split the ticket.

**I see skills twice, e.g. `/write-ticket` and `/ticket-flow:write-ticket`.**
You also have copies in `~/.claude/skills/`. Remove those copies to keep one
source.

**The doc reminder fires on every commit.**
It is a reminder, it never blocks. If no doc is concerned, Claude says so and
commits.

**The `orchestra` pane does not appear.**
Check the plugin is installed (`/plugin`), then run `/orchestra`. A failing
mod is named in the transcript once per load; `claude --debug` gives details.
