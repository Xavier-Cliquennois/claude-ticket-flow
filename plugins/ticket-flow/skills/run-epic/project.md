# run-epic as the coordinator of a Claude Project

Read this file when you are the coordinator of a Claude Project: you can start
threads in it. You then run the epic with **one thread per ticket** instead of
background sub-agents. Each thread is a full session with its own machine, so
nothing is shared but the repository and the user's usage limits.

## What stays, what goes

Read first `cloud.md` in the folder of the `deliver-ticket` skill, sections
« GitHub », « Merging from the cloud » and « Status labels instead of the board »:
they apply to you as they do to the threads. The board paragraph of `SKILL.md`
§2 then means those labels, and the repository name comes from the project, not
from `gh repo view`.

From `SKILL.md`, keep: which epic (§0), the pre-flight on tickets (§1), « The
epic's tickets », « Only your plan moves », « Ticket count », the « Vagues »
section and its write procedure, the « reste » case of §2 (you create the follow-up
ticket and close the original), the triage of what deliveries reveal, and the
closing (§4).

Drop, because each thread has its own machine: the machine registry, the
disk and memory checks, the compiler and git config snapshot, the cleanup of
worktrees and build folders, `agent-usage` and the « Effort » table (usage per
thread is in Project settings > Usage), and the prompt of §3 (the one below
replaces it).

Rules that need a command (`gh api`, `git`) suppose that you have a shell and
the repository. Without them, use the GitHub tools you do have, or ask a thread
to do it and report. Never say something was checked when you could not.

## Before launching

1. Read the `### Exécution` block of the project's `CLAUDE.md`: number of
   threads at once (3 if absent), what needs the user's computer, who agrees to
   a merge.
2. Every ticket passes the size gate and has its labels and its « Fini quand ».
   A ticket already `statut:en-cours` is being delivered elsewhere: leave it out
   of the plan and say so.
3. Sort the tickets:
   - **cloud**: the default;
   - **local**: label `local`, or named by the user. Started on the user's
     computer only if the user asked for it in this conversation or says yes to
     the plan; otherwise parked, and named in the plan;
   - **parked**: needs a human eye or a decision.
4. Waves as in `SKILL.md`: « bloqué par » links first, then no two tickets on
   the same files at the same time.
5. Show the plan (waves, model and effort, where each ticket runs, merge order,
   parked tickets) and wait for the user's « go ».

## Launching a thread

Launch when the ticket is unblocked, fewer threads than the cap are working, and
no working thread touches its files. A blocker counts as done only once its PR
is **merged**: a thread creates its branch from the merge target as it is then.
Local threads count in the cap.

Name the model and the effort of the ticket's labels in the request
(`model:opus` → Opus, `model:sonnet` → Sonnet, never Fable). For a local ticket,
say that it must run on the user's computer, in a worktree.

Fill every <...>; delete lines that do not apply.

```
Tu livres le ticket #<N> : « <titre> » (épic #<E>), dépôt <owner/repo>.
Modèle : <Opus | Sonnet>, effort : <medium | high>.
Lieu : <dans le cloud | sur mon ordinateur, dans un worktree>.

Suis le skill deliver-ticket (ticket-flow) en mode fil. Si tu ne le vois pas,
arrête-toi et dis-le : ne l'improvise pas.
Lis d'abord le CLAUDE.md, puis le ticket en entier, commentaires compris.

Base de la branche et de la PR : `<cible de fusion>`, exactement.
Périmètre : ce ticket seulement. Fichiers attendus : <liste>.
En parallèle : <#M sur tels fichiers>. N'y touche pas.
Pousse ta branche à chaque commit vert.
Reprise (<à retirer sauf relance>) : la branche `<branche>` existe déjà, continue-la,
même si le ticket porte `statut:en-cours`.

Lance toi-même l'agent `reviewer` si la règle de revue le demande, corrige, puis
arrête-toi AVANT la fusion avec le rapport « PRÊT À FUSIONNER ».
Donne le SHA complet relu, le SHA actuel de la PR s'il diffère (et pourquoi), et
le numéro de la PR.
Tu ne fusionnes que sur mon message « fusionne <SHA> », sans rebase ni commit après.
Un besoin hors périmètre est une ligne du rapport, pas du code ni un ticket.
```

## When a thread reports

- **PRÊT À FUSIONNER**: check that every « Fini quand » box has a proof, that
  the review the rule calls for ran with no BLOQUANT left, and that the open PR
  has the expected base and the head the thread reported. That head may differ
  from the reviewed SHA only by commits the round rules exempt (a fix with its
  proof per finding that needs no new review, or docs, comments and tests only);
  anything else, a commit of the platform included, goes back to the thread for
  a review of those commits. Then show the user the PR and wait for their
  agreement, unless `cloud.md` « Merging from the cloud » lets you go on. Read
  the head once more, and send « fusionne <that SHA> » to that thread. **One
  merge at a time**: the next one waits until this one is proved.
- **FUSIONNÉ**: proved by GitHub, never by the report: the PR is `merged`, its
  base is the merge target, its head is the SHA you sent. Then read the
  ticket's state (« reste » in the report → create the follow-up now), update
  « Vagues », and launch what is now unblocked. A thread still working rebases
  before its own report. One already waiting for its merge is asked to rebase
  and report again only when the merged work touches what it covers, or GitHub
  refuses its merge.
- **BLOQUÉ / NON LIVRÉ**: comment the ticket, park it, launch the next one. A
  Sonnet ticket stuck on a technical difficulty is started once more on Opus, in
  a new thread that resumes the pushed branch (« Reprise » line of the prompt).
- **No news**: a thread that waits for a permission or an answer does not
  report. Look at its state before you conclude anything, and tell the user
  what it waits for.
- **Local thread stopped**: the computer sleeps or the app is closed. Tell the
  user, keep the ticket's slot free for a cloud ticket, never restart it in
  the cloud on your own.

Two rounds of review at most, as in `SKILL.md`. A question to the user is plain
text in the conversation, and the other threads keep going.

## Limits to state in the plan

- The cap is a rule you follow, not one the platform enforces: count the
  working threads before each launch.
- Threads draw on the user's usage limits like local agents do.
- What is not on GitHub (a report in a thread, an « à trier » line) can be lost:
  post it on the ticket.
