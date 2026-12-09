---
name: review-ticket-codevo
description: "Rebase the next ticket of a spec onto the spec branch, resolve the conflicts, and stage its changes there for you to review and commit."
argument-hint: "[spec slug]"
disable-model-invocation: true
license: MIT
---

Move the next ticket that `implement-spec-codevo` built onto the **spec branch** as staged changes, then stop. The user reviews what is staged, commits it, and runs this skill again for the ticket after it. Staging is where you stop: the commit on the spec branch is the user's, and nothing is pushed.

## 1. Find the next ticket

With a slug, switch to `spec/<slug>`. With no argument, the current branch is the spec branch and its name gives the slug. On any other branch, ask which spec.

Stop if `git status --porcelain` prints anything, and say what is there: usually the ticket the last run staged, still waiting for its commit.

The next ticket is the lowest-numbered one in `.factory/tickets/<slug>/` whose `Status:` is `todo` on the spec branch. Its branch is `ticket/<slug>/<NN>-<name>`, and the ticket file on that branch (`git show <ticket branch>:<ticket path>`) says how far it got:

- **No `todo` ticket:** every ticket is in the spec branch. Name `finish-spec-codevo` as the next step, in the current host's form, and stop.
- **No such branch, or `Status: todo` on it:** the ticket is not finished. Show the decisions in it whose `Answer:` is empty, name `implement-spec-codevo` as the next step, and stop.

## 2. Rebase

The ticket's own commits are `<Base>..<ticket branch>`, where `Base` is the `Base:` line of the ticket file on its branch. What lies under `Base` is the earlier tickets, and the spec branch already holds those as the user committed them.

Run `git rebase --onto spec/<slug> <Base> <ticket branch>`.

On a conflict, read both sides before you edit. The spec branch's side is what the user committed in review: keep it, and fit the ticket's change to it. Continue with `GIT_EDITOR=true git rebase --continue`. When the two sides cannot both hold, run `git rebase --abort`, switch back to the spec branch, and ask the user which one wins.

After a rebase that stopped on a conflict, run the repository's full checks and read their output. Fix what a resolution broke and commit the fix on the ticket's branch.

Then set the ticket's `Base:` line to the tip of the spec branch (`git rev-parse spec/<slug>`) and, when that changed the line, commit the ticket file on the ticket's branch. The ticket's commits start there now: a second run of this step, `review`, and `refactor` all read them from that line.

## 3. Stage

Switch to the spec branch and run `git merge --squash <ticket branch>`. It stages the ticket's changes and commits nothing.

## 4. Stop

Report to the user:

- the ticket, and what it makes work;
- each conflict the rebase hit, with its `file:line` and how you resolved it, and the result of the checks;
- every decision in the ticket whose `Answer:` is empty, in full;
- the tickets still to come.

Then name what is next: the user reviews the staged changes (`git diff --cached`) and commits them, then runs this skill again, `/review-ticket-codevo` in Claude Code (`/factory:review-ticket-codevo` from the plugin) or `$review-ticket-codevo` in Codex.
