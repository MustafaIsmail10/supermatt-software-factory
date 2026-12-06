---
name: grilling
description: Grill the user relentlessly about an experiment, feature, or research direction, give them the papers to read first, and keep the session in `.factory/grilling/` so it can resume later. Use when the user wants to start new work, stress-test their thinking, says "grill me", asks to poke holes in or be interviewed about a plan or design, or wants to continue a saved grilling session.
argument-hint: "[idea, or the slug of a saved session]"
license: MIT
---

Interview the user relentlessly until you share one understanding of **what** is being built or tested, in every detail, and of the general **how**. Map this as a **design tree**: every decision branches into the decisions that hang off it.

This skill ends at a shared understanding. It writes no spec and no code.

## The session file

Every session lives in `.factory/grilling/<slug>.md`. `<slug>` is a short kebab-case name for the work: propose one when the user has stated the idea, and the spec and tickets reuse it. Create the file then, and rewrite it after every round of answers and every reading update, so the user can stop at any point and lose nothing. The file is the session: write it for a fresh agent that has not seen this conversation.

<session-template>

# Grilling: <title>

Kind: experiment | feature
Status: open | ready-for-spec
Updated: <YYYY-MM-DD>

## Idea

The idea in the user's own words, then the current one-paragraph statement of what is being built or tested.

## Reading list

| # | Paper | Link | Why it matters here | Read | State |
| --- | --- | --- | --- | --- | --- |
| 1 | Title, first author, year, venue | URL | The decision it informs | must or skim, and which sections | unread, read, or skipped |

Below the table, one line per read paper: what the user took from it.

## Settled

1. **<decision>**: <answer>. Why: <reason, citing a paper by its number where one drove it>.

## Open

- <question> (waits on: <a decision, a paper number, or "ready to ask">)

## How

The general approach as settled so far.

## Results

What is recorded, in what format, where it is stored, and what counts as success or a stop.

</session-template>

**Resuming.** When the argument names a saved session, or the user asks to continue and `.factory/grilling/` holds one, read the file, tell the user in a few lines where things stand (what is settled, what is open, which reading is still unread), and carry on from its open questions. Never re-ask a settled decision. With several sessions and no name, ask which one.

## Reading list

Before the first round of questions, find the prior work the idea rests on, so the user decides with the literature in front of them.

- Search the web for primary sources: papers (arXiv, conference proceedings, journals) and the code or benchmarks they released. Run the search in a sub-agent when one is available, so the reading stays out of this context.
- Open every paper you list, and take its link from the page you opened. A paper you recall but did not open in this session does not go on the list. If you cannot search the web, say so and ask the user which papers they already have, instead of listing from memory.
- List three to seven papers, must-reads first. For each give the title, first author, year, and venue, the link, one sentence on which decision of *this* work it informs, and the sections to read.
- Include the strongest work that argues against the idea or has already done it. If the idea has been done, tell the user plainly before anything else.
- Then let the user choose: read now, or keep going. Questions that do not depend on the reading go ahead. Questions that do wait under **Open** with the paper's number.
- When the user comes back from reading, ask what they took from each paper, record it, and let it reshape the tree. Search again whenever a decision turns on something the list does not cover.

Skip the reading list only when the work has no prior art worth reading, such as a routine feature, and say that you skipped it and why.

## What the tree must cover

- **What.** The goal and why now, the exact scope, and what is out. For an experiment: the question, the hypothesis and the result that would change the user's mind, the baselines, the data, and the metrics. For a feature: who uses it, each behavior they can observe, the inputs and outputs, and the edge cases.
- **How, in general.** The approach, the main components, what existing code it builds on, what is new, and the main risks. Stop at the level of components and their interfaces: slicing the work is `to-tickets`' job.
- **Results.** For an experiment, and for any work that produces measurements: what each run records, in what format, where results are stored and whether they are committed, how runs are compared with the baseline, what counts as success, and what stops the work early. Ask these. Never assume a location or a format.
- **Checking.** For a feature: how the user will know it works.

## Rounds

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask at most four frontier questions in one round, or the native question tool's lower per-call limit, starting with the ones whose answers remove the most other questions: number each question and give your recommended answer. Before sending, test each pair: when any option of one question would answer or reshape another, the second moves to the next round. Then wait for the user's answers before the next round.

Every choice question includes the smallest option: do nothing, reuse what exists, or defer. Recommend it unless you can name a concrete case the user will hit where it fails. When you recommend more, name what it adds (a field, a state, a command, a file, a concept) and what breaks without it.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Update the session file, recompute the frontier, and ask the next round.

## Asking questions

Ask in the main conversation through the host's live question capability when it is available, permitted in the current mode, and can represent the question: `AskUserQuestion` in Claude Code, `request_user_input` in Codex (or `request_user_input_async` when that is the exposed permitted form).

Follow the live schema. Put the recommended option first, mark it as recommended when the schema supports that, and describe each option's tradeoff. Keep each question's Q-number in its prompt. Use the tool's built-in custom-answer field instead of adding an `Other` option. An open question goes to chat when the tool cannot represent free text. When no native question capability is usable, use chat.

Wait for the user's actual answers before dependent work, the next round, or confirmation of shared understanding. An asynchronous question call returning is not an answer. A preselected option, timeout, cancellation, or unanswered question leaves that decision open.

For chat questions, use this format:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body>

➡️ <your recommended answer>
```

## Facts and decisions

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (the codebase, a tool, a paper), dispatch a sub-agent to find it when available; otherwise look it up yourself. Anything you could look up yourself is never a question for the user. An unfinished lookup is an unsettled prerequisite: only the questions downstream of it wait, and the rest of the frontier goes out now. A question's premise is a fact too: when sources disagree on it or the user disputes it, settle it with the most direct evidence you can get before the decision that rests on it goes back to the user. The _decisions_ are the user's: put each to them and wait.

Ask only questions whose answer changes what gets built, what gets measured, or what the user sees. A detail the implementer can settle alone is not a question, so it never joins the tree.

## Done

The session is done when the frontier is empty and the user confirms you have reached a shared understanding. Set `Status: ready-for-spec` in the session file, then tell the user to run `to-spec` with the slug: `/to-spec <slug>` in Claude Code (`/supermatt:to-spec <slug>` from the plugin) or `$to-spec <slug>` in Codex.
