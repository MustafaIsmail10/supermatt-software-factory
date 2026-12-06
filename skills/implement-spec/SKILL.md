---
name: implement-spec
description: "Take every open ticket of a spec through implement, each in its own sub-agent on a stacked branch, with one pull request per ticket into the spec branch."
argument-hint: "[spec slug]"
disable-model-invocation: true
license: MIT
---

Take every `todo` ticket of one spec through `implement`, one after another, then stop. Each ticket gets its own sub-agent, its own branch, and its own pull request into the **spec branch**. The ticket branches form a **stack**: each is cut from the one before it, so a ticket builds on the tickets before it while their pull requests are still open.

You are the orchestrator: the sub-agents write the code and open the pull requests. Run them one after another, never in parallel, and read each return before you start the next.

## 1. Find the spec and its stack

With a slug, that is the spec. With no argument, take the one slug that still has `todo` tickets. With several, ask which.

The spec branch is `spec/<slug>`. A ticket's branch is `ticket/<slug>/<NN>-<name>`, after its file name.

Stop if the working tree has changes outside `.factory/`: they would land in the first ticket's commit.

- **No spec branch yet:** create it from the current commit, commit the slug's uncommitted `.factory/` files on it by the repo's convention, and push it with `git push -u origin spec/<slug>`.
- **Otherwise:** switch to it and run `git pull --ff-only`.

The **tip** is the branch the next ticket is cut from: the highest-numbered ticket branch whose pull request into the spec branch is still open (`gh pr list --base spec/<slug> --state open`), or the spec branch when none is open. Switch to it.

## 2. Read the tickets

List the slug's tickets as they stand at the tip. The run takes every `todo` ticket, in number order.

Read each of them now. When two acceptance criteria cannot both hold, within one ticket or between two, ask the user which one wins and record the answer in the ticket. The sub-agents have no user to ask, so a conflict found later ends the run.

Name the tickets in the order they will run, the spec branch, and the tip, then start. With no `todo` ticket, say so and stop.

## 3. Run each ticket

For each ticket, spawn a fresh sub-agent with this brief, giving [TICKET.md](TICKET.md), the file beside this one, by its absolute path: "Read `<path of TICKET.md>` and follow it for the ticket at `<ticket path>`. Its branch is `<ticket branch>`, cut from `<tip>`, and its pull request goes into `spec/<slug>`."

That sub-agent runs `implement`, which spawns a sub-agent for each of its stages. On a host where a sub-agent cannot spawn its own, follow TICKET.md yourself for each ticket, so that every stage still runs in a fresh context.

Read what comes back:

- **A pull request:** the ticket's branch is the new tip. Start the next ticket.
- **A draft pull request, or none:** the run ends here, because every later ticket is cut from this one. Keep what came back for step 4.

## 4. Stop

Report to the user:

- each ticket that ran: its pull request, the review's verdict, and how many findings were fixed and how many are left in the pull request for them to pick;
- the ticket the run ended on, if any, with what its sub-agent returned, in full;
- the tickets not reached.

Then give the rules of the stack, with the real branch names filled in:

- **Merge in ticket order**, lowest number first. After a merge commit, the next pull request shows only its own ticket and merges with no rebase.
- **After a squash or rebase merge** of a ticket, restack what is above it, from the top branch of the stack: `git fetch && git rebase --update-refs --onto origin/spec/<slug> <merged ticket's branch>`.
- **After a change to a ticket's branch**, such as a fix for a finding left in its pull request, restack from the top branch the same way: `git rebase --update-refs <changed branch>`.
- **After a restack**, push every branch it moved: `git push --force-with-lease origin <branches>`.

Name the next step in the current host's form. After a run that ended early, it is `implement-spec` again, once the user has settled what the ticket returned: `/implement-spec <slug>` in Claude Code (`/factory:implement-spec <slug>` from the plugin) or `$implement-spec <slug>` in Codex. Once every ticket's pull request is merged, it is `pr` on the spec branch: `/pr` (`/factory:pr`, or `$pr` in Codex).

Merging is the user's call.
