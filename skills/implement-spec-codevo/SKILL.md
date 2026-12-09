---
name: implement-spec-codevo
description: "Take every open ticket of a spec through implement on local stacked branches: every finding fixed, every decision that waits on you recorded in its ticket, nothing pushed."
argument-hint: "[spec slug]"
disable-model-invocation: true
license: MIT
---

Take every `todo` ticket of one spec through `implement`, one after another, then stop on the **spec branch**. Each ticket gets its own sub-agent and its own local branch. The ticket branches form a **stack**: each is cut from the one before it, so a ticket builds on the tickets before it. Nothing is pushed and no pull request is opened. The user moves the tickets into the spec branch one at a time with `review-ticket-codevo`, then merges it with `finish-spec-codevo`.

You are the orchestrator: the sub-agents write the code. Run them one after another, never in parallel, and read each return before you start the next. Once the first sub-agent starts, the run never waits for the user: what a sub-agent would ask becomes a **decision** recorded in its ticket.

## 1. Find the spec and its stack

With a slug, that is the spec. With no argument, take the one slug that still has `todo` tickets. With several, ask which.

The spec branch is `spec/<slug>`. A ticket's branch is `ticket/<slug>/<NN>-<name>`, after its file name.

Stop if the working tree has changes outside `.factory/`: they would land in the first ticket's commit.

- **No spec branch yet:** create it from the current branch and record that branch as its **parent**, the branch `finish-spec-codevo` merges into: `git config branch.spec/<slug>.codevo-parent <current branch>`. Then commit the slug's uncommitted `.factory/` files on the spec branch by the repo's convention.
- **Otherwise:** switch to it.

A ticket is **in the spec** once its file on the spec branch says `Status: done`: `review-ticket-codevo` moved it there. The stack is the branches of the tickets not in the spec yet. The **tip** is the branch the next ticket is cut from: the highest-numbered branch of the stack, or the spec branch when the stack is empty. Switch to it.

## 2. Read the tickets

List the slug's tickets as they stand at the tip. The run takes every `todo` ticket, in number order.

A `todo` ticket can carry decisions from an earlier run, under `## Decisions`. For each one whose `Answer:` is empty, ask the user now, write the answer on that line, and commit the ticket file on the ticket's branch. This is the last point where the user can be asked.

Name the tickets in the order they will run, the spec branch, and the tip, then start. With no `todo` ticket, switch to the spec branch, say so, and stop.

## 3. Run each ticket

For each ticket, spawn a fresh sub-agent with this brief, giving [TICKET.md](TICKET.md), the file beside this one, by its absolute path: "Read `<path of TICKET.md>` and follow it for the ticket at `<ticket path>`. Its branch is `<ticket branch>`, cut from `<tip>`."

That sub-agent runs `implement`, which spawns a sub-agent for each of its stages. On a host where a sub-agent cannot spawn its own, follow TICKET.md yourself for each ticket, so that every stage still runs in a fresh context.

When it returns, read the ticket's `Status:` on its branch:

- **`done`:** the ticket's branch is the new tip. Start the next ticket.
- **`todo`:** the run ends here, because every later ticket is cut from this one.

## 4. Stop

Switch to the spec branch, then report to the user:

- each ticket that ran: its branch, the review's verdict, how many findings were fixed, and each decision recorded in its ticket, in one line;
- the ticket the run ended on, if any, with its decisions in full;
- the tickets not reached.

Name the next step in the current host's form:

- **For the finished tickets**, it is `review-ticket-codevo`, once per ticket: `/review-ticket-codevo` in Claude Code (`/factory:review-ticket-codevo` from the plugin) or `$review-ticket-codevo` in Codex.
- **After a run that ended early**, it is also `implement-spec-codevo` again, which asks for the answers to the ticket's decisions before it starts: `/implement-spec-codevo <slug>` (`/factory:implement-spec-codevo <slug>`) or `$implement-spec-codevo <slug>`.
