---
name: implement
description: "Implement one ticket from .factory/tickets, following the best-practices skill for its language, then stop for review."
argument-hint: "[ticket path, or spec slug for its next ticket]"
disable-model-invocation: true
license: MIT
---

Implement exactly one ticket, then stop. Review and refactoring are separate steps the user runs afterwards.

## 1. Pick the ticket

- With a ticket path, that is the ticket.
- With a slug, take the lowest-numbered ticket in `.factory/tickets/<slug>/` whose `Status:` is `todo` and whose every `Blocked by:` ticket is `done`.
- With no argument, do the same over the one slug that still has `todo` tickets. With several, ask which.

Name the ticket you picked before you start. If a blocker is not `done`, or no ticket is eligible, say what waits on what and stop.

Read the ticket in full, then the sections of its spec that it points to or the work needs.

When two acceptance criteria cannot both hold, ask the user which one wins before you write code, and record the answer in the ticket. A conflict resolved in silence comes back as a review finding.

## 2. Prepare

On the default branch, create a branch named by the repo's convention. Then record the starting commit in the ticket, as a `Base: <sha>` line under `Status:`, from `git rev-parse HEAD`. `review` and `refactor` read their diff from that line.

Find the language of the code the ticket touches and load the **Best practices** skill for it from [the language table](../../references/languages.md). Follow it for the whole ticket, including how it says to test.

## 3. Build

Build what the ticket asks and nothing more. An improvement you notice outside the ticket goes in your final message, not in the diff.

- **`implement` ticket:** write the code and its tests the way the best-practices skill directs.
- **`refactor` ticket:** behavior stays the same. If the code has no tests, pin its current behavior with tests first and commit them on their own. Then change the structure and leave test files alone, except for a mechanical rename or move: a test that has to change means behavior changed. When a step goes red, revert it and take a smaller step.
- **`run` ticket:** run the experiment as the spec's **Method** says, and record the results exactly as its **Results plan** says: what, where, and in what format. Report the numbers against the spec's success and stop criteria. Never tune, rerun, or drop a run to improve a result without telling the user.

Watch the size. If the diff passes 500 lines before the criteria are met, stop, say how far you got, and propose how to split the ticket.

## 4. Check and commit

Run the repository's full required checks (tests, linter, type checker, formatter) and read their output: a command that exited is not a check that passed. Run them bare, never through an output filter. Fix what is red.

Then tick each acceptance criterion you verified in the ticket, set `Status: done`, and commit the work together with the ticket file. Write the commit message by the repo's convention and name the ticket path in it. Chain the checks and the commit on their exit statuses (`&&`), so a red check stops the commit. A criterion you could not verify stays unticked, the status stays `todo`, and you say why.

## 5. Stop

Report in a few lines: the ticket, what now works, the checks you ran and their results, the size of the diff, the skills you loaded, and anything you noticed outside the ticket. Then name the next step: `/review` in Claude Code (`/supermatt:review` from the plugin) or `$review` in Codex.

Do not review, refactor, or open a pull request here.
