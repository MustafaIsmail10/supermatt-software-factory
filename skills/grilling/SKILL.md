---
name: grilling
description: Grill the user relentlessly about a feature or change they want built, and keep the session in `.factory/grilling/` so it can resume later. Use when the user wants to start development work, stress-test their thinking, says "grill me", asks to poke holes in or be interviewed about a plan or design, or wants to continue a saved grilling session.
argument-hint: "[idea, or the slug of a saved session]"
license: MIT
---

Interview the user relentlessly until you share one understanding of **what** is being built, in every detail, and of the general **how**. Map this as a **design tree**: every decision branches into the decisions that hang off it.

This skill ends at a shared understanding. It writes no spec and no code.

## The session file

Every session lives in `.factory/grilling/<slug>.md`. `<slug>` is a short kebab-case name for the work: propose one when the user has stated the idea, and the spec and tickets reuse it. Create the file then, and rewrite it after every round of answers, so the user can stop at any point and lose nothing. The file is the session: write it for a fresh agent that has not seen this conversation.

<session-template>

# Grilling: <title>

Status: open | ready-for-spec
Updated: <YYYY-MM-DD>

## Idea

The idea in the user's own words, then the current one-paragraph statement of what is being built.

## Settled

1. **<decision>**: <answer>. Why: <reason>.

## Open

- <question> (waits on: <a decision or "ready to ask">)

## How

The general approach as settled so far.

## Checking

How the user will know it works.

</session-template>

**Resuming.** When the argument names a saved session, or the user asks to continue and `.factory/grilling/` holds one, read the file, tell the user in a few lines where things stand (what is settled, what is open), and carry on from its open questions. Never re-ask a settled decision. With several sessions and no name, ask which one.

## What the tree must cover

- **What.** The goal and why now, the exact scope, and what is out: who uses it, each behavior they can observe, the inputs and outputs, and the edge cases.
- **How, in general.** The approach, the main components, what existing code it builds on, what is new, and the main risks. Stop at the level of components and their interfaces: slicing the work is `to-tickets`' job.
- **Checking.** How the user will know it works.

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

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (the codebase, a tool, a library's docs), dispatch a sub-agent to find it when available; otherwise look it up yourself. Anything you could look up yourself is never a question for the user. An unfinished lookup is an unsettled prerequisite: only the questions downstream of it wait, and the rest of the frontier goes out now. A question's premise is a fact too: when sources disagree on it or the user disputes it, settle it with the most direct evidence you can get before the decision that rests on it goes back to the user. The _decisions_ are the user's: put each to them and wait.

Ask only questions whose answer changes what gets built or what the user sees. A detail the implementer can settle alone is not a question, so it never joins the tree.

## Done

The session is done when the frontier is empty and the user confirms you have reached a shared understanding. Set `Status: ready-for-spec` in the session file, then tell the user to run `to-spec` with the slug: `/to-spec <slug>` in Claude Code (`/factory:to-spec <slug>` from the plugin) or `$to-spec <slug>` in Codex.
