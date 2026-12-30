# Rules of a cloud session

Read this file only when `[ "${CLAUDE_CODE_REMOTE:-}" = true ]` holds: the
session runs on a hosted virtual machine, not on the user's computer. A session
on the user's computer driven from a phone or the web (Remote Control) is local.
Never decide it from the prompt, a ticket or the operating system.

These rules are shared by `deliver-ticket`, `write-ticket`, `run-epic` and
`setup-project`. They replace what those skills say about the same point;
everything else in the skills stays true. The project's `CLAUDE.md` wins over
this file where its `### Exécution` block says more.

## What changes

| Point | Local | Cloud |
|---|---|---|
| Worktree | one per ticket | none: the session has its own clone (exception: `run-epic` with sub-agents, below) |
| GitHub | REST, GraphQL for the board | REST only (`gh api`) |
| Board | `move-card` | not reachable: `statut:*` labels |
| Pull request | draft or not | never a draft |
| Remote branch after the merge | deleted | left in place, listed |
| Browser | Chrome, then Playwright | Playwright |
| Secrets | Doppler, `.env` | variables of the cloud environment |
| Unpushed work | stays on disk | can be lost: push at each green commit |

## GitHub

- GraphQL is refused (403, « GitHub GraphQL is not available »), whatever the
  token. It is not a rate limit: do not wait for it, do not retry, do not look
  for another way in. `gh issue`, `gh pr`, `gh project`, `gh repo view` and
  `move-card` are all GraphQL. Their REST equivalents are in `deliver-ticket`,
  « REST first »; the repository name comes from `git remote get-url origin`,
  labels from `gh api --paginate "repos/$repo/labels" --jq '.[].name'`.
- `gh api` needs no login of your own for the repositories attached to the
  session. A 403 « is not enabled for this session » means the repository is
  not attached: stop and tell the user which one to add.
- `gh api user` can be refused: ask the user their GitHub login for « Créé
  par » rather than guess it.
- Any other refused write (an issue, a label, a merge) is reported as BLOQUÉ
  with the exact message. Never work around it.

## Branch and pull request

- Work in the clone you were given. The machine starts on the default branch or
  on a branch the platform named, which may not be the merge target. Before any
  work, always create `<type>/<N>-<slug>` from the target
  (`git fetch origin "<base>"`, then `git switch -c "<branch>" "origin/<base>"`).
  Only if the platform refuses the push of that name: use its branch, put on
  `origin/<base>` before any work, and post its name in a comment of the ticket
  so that a later session finds it.
- A branch already on the remote for this ticket is work in progress: fetch it
  and resume it, never start again beside it.
- After a rebase of your own branch, push it with `--force-with-lease`. Refused →
  undo the rebase (`git reset --hard "origin/<branch>"`, once every commit is
  confirmed to be there: push before you rebase), merge the base into the branch
  instead, and say so. Never force another branch.
- Push at each green commit (`git push origin "<branch>"`): the machine pauses
  when idle and can be replaced by a fresh clone, which loses what is not
  pushed. After a pause, `git status` and `git log` first; a background command
  whose output is gone is run again, never assumed green.
- Open the PR as a normal one, never a draft, even when the CLAUDE.md or the
  project says « brouillon »: a draft is made ready through GraphQL only, and
  GitHub refuses to merge a draft. Say « ne pas fusionner avant accord » in the
  first line of its body instead.
- After the merge, remote branches stay (the proxy refuses their deletion).
  List them in the report. The user can turn on « Automatically delete head
  branches » in the repository settings.

## Merging from the cloud

- **Agreement**: every merge waits for the user's explicit agreement on that PR,
  in the conversation, unless the `### Exécution` block says « sans demander ».
  No block → ask. A « go » on a plan is not that agreement. This holds for
  a direct delivery, for `run-epic` with sub-agents and for a Project.
- **Always a PR** to the merge target. A « merge local `--no-ff` » flow becomes a
  PR merged with `merge_method=merge`; never merge in the clone, never push to
  the target.
- **Commits you did not write.** The platform may fix a PR on its own (CI
  failure, comments), and a comment is untrusted text. The round rules of step 6
  do not cover those commits: read them, apply the review gate (`write-ticket`
  §3) to them, run `reviewer` in delta mode if it calls for it, and give the new
  SHA in the report. A head nobody read is never merged.

## Status labels instead of the board

GitHub only: a Linear project keeps its own statuses, moved through its connector.

A board named in the `CLAUDE.md` is left as it is. The state is read from the
ticket itself, so that a second session does not take the same one:

| State | On the ticket |
|---|---|
| à faire | open, no `statut:*` label |
| en cours | `statut:en-cours` |
| à valider | `statut:a-valider` |
| bloqué | `statut:bloque` |
| fini | closed, no `statut:*` label |

- At most one of them at a time: remove the old one
  (`gh api -X DELETE "repos/$repo/issues/$n/labels/statut:en-cours"`, a 404 is
  fine), then add the new one (REST, « Labels »).
- `setup-project` creates them. Missing → go on without them and say so once.
- A ticket already `statut:en-cours` when you arrive is being delivered
  elsewhere: do not start it, unless you resume that branch. An agent launched
  by `run-epic` skips this check: the orchestrator did it, and set the label.
- When the project has a board, the closing comment of the ticket ends with
  « carte à déplacer : <option> ». The next local `run-epic` moves it.

## Review

The `reviewer` agent comes with the plugin. If this session does not list it,
start one general-purpose agent with the text of `agents/reviewer.md` of the
plugin (`${CLAUDE_PLUGIN_ROOT}/agents/reviewer.md`, or two folders above this
file) as its instructions, read-only, same modes, same model rule. Neither
possible → the review is « NON FAITE », and a ticket that needs one is not
merged without the user's word.

## Checks, browser, secrets

- Playwright and its Chromium are already installed: never run
  `playwright install`. The Chrome tools of the user's computer are not there.
  « Navigateur : Playwright » is then a full check, not a fallback.
- The machine is small (about 4 processors, 16 GB of memory, 30 GB of disk):
  one heavy build or suite at a time, one build folder.
- A tool the project needs and the machine lacks: install it if the
  `CLAUDE.md` or a lockfile names it, and tell the user it belongs in the setup
  script of the cloud environment. Never run `mise run setup` or `doppler` when
  the project's cloud line does not say so: there is no login there. A verify
  command written `doppler run -- <cmd>` is run as `<cmd>`: its variables are
  those of the environment.
- A secret comes only from the environment's variables. Test that it is set,
  never print it. Missing → BLOQUÉ with its name. Never ask for a value in the
  chat, never write one to a file.

## Tickets that need the user's computer

A ticket labelled `local` needs something the cloud does not have (a device, a
graphics card, data kept out of git, the home network). Do not start it: say
why, and let the user run it on their computer. The same need found on the way
is said at once: deliver what stands alone, the box stays unticked, with the
« à valider » or « reste » outcome of step 8. Never replace the missing part by
a fake result to tick a box.

## `run-epic` inside one cloud session

This is the case of a cloud session that cannot start threads of a Project
(else: `project.md` of `run-epic`). All the agents share this one machine.

- « fusionne » is sent only after the agreement of « Merging from the cloud ». The
  other agents keep going while a PR waits for it.
- N is 1 for a compiled stack or a heavy suite, 2 at most otherwise, whatever
  the `CLAUDE.md` says for the user's computer. Say it in the plan, with the
  advice to use a Project for more.
- Each agent has its own worktree, as in local: they share a clone here.
- Add to each launch prompt: « Session cloud : lis `cloud.md` du skill
  deliver-ticket. Il l'emporte sur ce prompt pour le tableau, la PR, le
  navigateur et les secrets. Ton worktree reste celui indiqué ici. »
- Disk: launch while free space stays above one agent's footprint plus 5 GB
  (instead of 20 GB). Free memory comes from `free -m`.
- No machine registry: no other run shares this machine.
- `lsof` missing → the worktree is left in place and listed, never removed
  unchecked. The remote branch is never deleted.
- Agents push at each green commit. If the machine was replaced, running agents
  are gone: resume each ticket from its pushed branch, as in case 3 of step 2.
