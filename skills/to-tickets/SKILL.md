---
name: to-tickets
description: Break a spec under .factory/specs into small tickets under .factory/tickets, refactoring first, each under 500 lines and declaring the tickets that block it.
disable-model-invocation: true
argument-hint: "[spec slug or path]"
license: MIT
---

# To Tickets

Break a spec into **tickets**: the smallest pieces of work that can each be built, checked, and reviewed alone. Each one declares the tickets that **block** it.

## Process

### 1. Read the spec

With a slug, read `.factory/specs/<slug>.md` in full. With no argument, use the one spec that has no directory under `.factory/tickets/` yet; with several, ask which.

### 2. Load the architecture skill and explore

Find the language of the code the spec touches and load the **Architecture** skill for it from [the language table](../../references/languages.md). Its rules decide where new code belongs and what counts as a refactor candidate.

Then spawn a read-only exploration sub-agent, so the file contents stay out of this context. Have it return: the current state of the code in the area, the module that should own each part of the spec under the architecture skill's rules, and the places where the existing structure makes this work hard. Without sub-agents, explore it yourself and say so.

### 3. Draft the tickets

**Refactor tickets come first.** "Make the change easy, then make the easy change." Where the exploration found structure that stands in the way (a module doing two jobs, a missing interface, a dependency pointing the wrong way), write a refactor ticket that fixes it before any ticket builds on it. A refactor ticket changes structure and never behavior. Write none when nothing stands in the way: do not invent cleanup.

**Implementation tickets follow**, each a narrow but complete piece: its code, its tests, and anything needed to see it work. For an experiment that usually means data loading, the method, the baseline, the metric, and the run loop as separate tickets.

**An experiment ends with a run ticket**: run the experiment and record the results exactly as the spec's **Results plan** says.

<ticket-rules>

- One ticket does one thing. If its title needs "and", split it.
- A finished ticket is verifiable on its own: a test passes, a command prints something, a run produces a file.
- Estimate each ticket's size: lines added plus lines changed, tests included. No ticket may exceed 500 lines. Split any ticket estimated above that. 500 is a ceiling and not a target: prefer the smallest ticket that is still verifiable on its own.
- Each ticket fits in one fresh context window.
- Every acceptance criterion is something a reviewer can check.

</ticket-rules>

Give each ticket its **blocking edges**: the tickets that must be done before it can start. List only direct blockers, and drop an edge another blocker already implies. A ticket with no blockers can start immediately.

A mechanical change too wide to fit one ticket (rename a shared symbol, retype a column) is sequenced as **expand, migrate, contract**: one ticket adds the new form beside the old, one ticket per batch of call sites moves callers over, and a last ticket deletes the old form. Every ticket leaves the checks green.

### 4. Quiz the user

Present the breakdown as a numbered list. For each ticket show its title, type, estimated size, what blocks it, and what it delivers. Ask:

- Does the granularity feel right?
- Are the blocking edges correct?
- Should any ticket be merged, split, or dropped?

Iterate until the user approves the breakdown.

### 5. Write the tickets

Write one file per ticket to `.factory/tickets/<slug>/<NN>-<name>.md`, numbered from `01` in dependency order (blockers first), using the template below. Never write one combined file.

Then stop. Tell the user the three ways on, in the current host's form:

- `implement` takes one ticket per run through build, review, and refactor: `/implement <slug>` in Claude Code (`/factory:implement <slug>` from the plugin) or `$implement <slug>` in Codex.
- `implement-spec` takes every ticket in one run, each on its own branch with its own pull request: `/implement-spec <slug>` (`/factory:implement-spec <slug>`) or `$implement-spec <slug>`.
- `implement-spec-codevo` takes every ticket in one run on local branches, with no pull request: the user reviews each ticket as staged changes on the spec branch. `/implement-spec-codevo <slug>` (`/factory:implement-spec-codevo <slug>`) or `$implement-spec-codevo <slug>`.

<ticket-template>

# <NN>: <Ticket title>

Status: todo
Type: refactor | implement | run
Size: ~<N> lines
Blocked by: <NN, NN> (omit this line when nothing blocks it)
Spec: ../../specs/<slug>.md

**What to build:** what this ticket makes work, in a few sentences, and which section of the spec it comes from.

**Where it goes:** the module that owns this change and the interface it adds or changes, under the architecture skill's rules.

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</ticket-template>

Name modules and interfaces in a ticket, not line-level code: the implementer reads the code as it is that day.
