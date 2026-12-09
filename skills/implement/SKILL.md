---
name: implement
description: "Take one ticket from .factory/tickets through build, review, and refactor, each in its own sub-agent, then stop. Use when the user asks to implement or build a ticket, or when `implement-spec` hands over a ticket."
argument-hint: "[ticket path, or spec slug for its next ticket]"
license: MIT
---

Take exactly one ticket through **build**, **review**, **fix**, and **refactor**, then stop. You are the orchestrator: every stage runs in its own fresh sub-agent, and you write no code yourself. Each sub-agent gets the ticket path and the brief below, and never a summary of what an earlier stage did: a reviewer that has heard the builder's account shares its blind spots.

Run the stages one after another, never in parallel, and read each one's return before you start the next.

Without sub-agents, follow [the host contract](../../references/harnesses.md): run each stage in a fresh session where possible, otherwise do the stages yourself in this order and say that no independent reviewer was available.

**Run by `implement-spec` or `implement-spec-codevo`.** Either one runs this skill once per ticket, with no user to ask. The ticket is picked and you are on its branch: start at step 2. Wherever a step stops to tell the user something, return it instead. Return the step 7 report whole, since the ticket's pull request or its recorded decisions are written from it, and name no next step.

## 1. Pick the ticket

- With a ticket path, that is the ticket.
- With a slug, take the lowest-numbered ticket in `.factory/tickets/<slug>/` whose `Status:` is `todo` and whose every `Blocked by:` ticket is `done`.
- With no argument, do the same over the one slug that still has `todo` tickets. With several, ask which.

Name the ticket you picked before you start. If a blocker is not `done`, or no ticket is eligible, say what waits on what and stop.

Read the ticket. When two acceptance criteria cannot both hold, ask the user which one wins before any sub-agent starts, and record the answer in the ticket. A conflict resolved in silence comes back as a review finding.

## 2. Prepare

On the default branch, create a branch named by the repo's convention. Then record the starting commit in the ticket, as a `Base: <sha>` line under `Status:`, from `git rev-parse HEAD`. A ticket that already has a `Base:` line keeps it: an earlier run started this ticket there. `review` and `refactor` read their diff from that line.

## 3. Build

Spawn a sub-agent with this brief, giving [BUILD.md](BUILD.md), the file beside this one, by its absolute path: "Read `<path of BUILD.md>` and follow it for the ticket at `<ticket path>`."

When it returns, read the ticket file. If its `Status:` is not `done`, stop here: tell the user what the builder returned (the question, the split it proposes, or the criterion it could not verify) and run no later stage.

## 4. Review

Spawn a fresh sub-agent with this brief: "Load and follow the `review` skill for the ticket at `<ticket path>`. You are run by `implement`: return the report and fix nothing."

Keep the report whole: the user sees it in step 7.

## 5. Fix

With no **P0** or **P1** finding, skip this step.

Spawn a sub-agent with this brief: "Load the `review` skill and follow its step 4 for the ticket at `<ticket path>`. You are run by `implement`. Fix exactly these findings:", then every P0 and P1 finding, copied in full. P2 and P3 findings stay unfixed: they are the user's to pick.

Run by `implement-spec-codevo`, the user has already picked every finding: send them all, P2 and P3 included, and skip this step only when the review found nothing.

If a P0 comes back unfixed, stop here and tell the user why, with the report.

## 6. Refactor

Skip this step for a `run` ticket whose diff changed no code.

Spawn a sub-agent with this brief: "Load and follow the `refactor` skill for the ticket at `<ticket path>`. You are run by `implement`."

## 7. Stop

Report to the user:

- the ticket, and what now works;
- the checks each stage ran and their results;
- the review's verdict and severity count, and each fixed finding with its commit;
- every finding left unfixed, in full, with its number;
- the refactor verdict and its commits;
- the skills the sub-agents loaded, and anything they noticed outside the ticket.

If the user then names findings to fix, send them to a sub-agent with the step 5 brief.

Then name the next step. While the slug still has `todo` tickets, that is `implement` again: `/implement <slug>` in Claude Code (`/factory:implement <slug>` from the plugin) or `$implement <slug>` in Codex. After the last ticket it is `/pr` (`/factory:pr`, or `$pr` in Codex).

Do not open a pull request here.
