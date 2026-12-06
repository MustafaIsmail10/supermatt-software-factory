---
name: to-spec
description: "Turn a grilling session or the current conversation into an experiment or feature spec under .factory/specs: no interview, just synthesis of what is already decided."
disable-model-invocation: true
argument-hint: "[slug of a grilling session]"
license: MIT
---

This skill turns what is already decided into a spec at `.factory/specs/<slug>.md`. Synthesize instead of re-grilling: you ask the user only the seam check in step 2 and any step 4 finding that needs a decision.

## Source

- With a slug, the source is `.factory/grilling/<slug>.md`.
- With no argument, it is the one session in `.factory/grilling/`. With several, ask which.
- With no session at all, the current conversation is the source: agree a short kebab-case slug with the user.

When the session still lists questions under **Open**, name them and stop, unless the user says to write the spec anyway. Then carry them into the spec's **Further notes** as open questions.

## Process

1. Read the session in full. Explore the repo to understand the current state of the code the work touches, if you haven't already.

2. For a feature only: sketch the seams at which the feature will be tested. Prefer existing seams to new ones and the highest seam possible. The fewer seams, the better: the ideal number is one. Check with the user that these seams match their expectations.

3. Write the spec with the template for the session's `Kind`. Every decision under **Settled**, **How**, and **Results** lands in the spec. A decision you cannot place goes under **Further notes** instead of being dropped. The reading list becomes **Background**, each paper with its link and what the user took from it.

4. Check the draft in a fresh context. This context wrote the spec, so it shares the spec's blind spots. Spawn one sub-agent with the draft, the session file, and repo access, and this brief: "Report: (a) places where the spec contradicts itself; (b) implementation decisions that the current codebase cannot support as written, citing the file; (c) decisions in the session that the spec drops or contradicts; (d) for a feature, behaviors that no implementation or testing decision covers; (e) for an experiment, a hypothesis the metrics cannot confirm or refute, a baseline that does not get the same treatment, and a result the results plan never records. Quote the spec line for each finding. Under 300 words."

   Without sub-agents, use a fresh session where possible. Otherwise review the draft yourself and say that no independent review was available.

   Fix the findings that have one clear fix. A finding that needs a decision goes to the user before you save.

5. Save the spec to `.factory/specs/<slug>.md` with `Status: ready`. Then delete `.factory/grilling/<slug>.md`, but only once check (c) came back clean: the spec now holds its decisions.

Finish with the spec's path, the fact that the session file was deleted, and the next step: `/to-tickets <slug>` in Claude Code (`/supermatt:to-tickets <slug>` from the plugin) or `$to-tickets <slug>` in Codex.

Name modules and their interfaces, not source file paths or code snippets: those go stale fast. A path is durable, and belongs in the spec, when it names a document the spec builds on or an existing test named as prior art.

<experiment-spec-template>

# <Title>

Kind: experiment
Status: ready

## Question

What we want to learn, and why it matters now.

## Hypothesis

A falsifiable statement: the expected direction and rough size of the effect, and the result that would refute it.

## Background

The papers and prior results this builds on, each with its link and what we take from it.

## Method

What is built and run: the model or system, the procedure, and the one thing being varied. The general how, not code.

## Baselines and controls

What the result is compared against, and how each baseline gets the same treatment (data, tuning budget, seeds).

## Data

Datasets, splits, preprocessing, and how leakage between splits is ruled out.

## Metrics

The primary metric and exactly how it is computed, then the secondary ones.

## Success and stop criteria

The result that counts as success, the result that counts as a negative, and what stops the work early.

## Results plan

What each run records, in what format, where it is stored, and how runs are compared, as settled in grilling.

## Budget

Compute, time, and number of runs.

## Implementation decisions

The modules built or modified and their interfaces, the configuration, and how a run is reproduced (seeds, config capture, environment).

## Out of scope

What this experiment deliberately does not test.

## Further notes

Anything else, including open questions carried over from grilling.

</experiment-spec-template>

<feature-spec-template>

# <Title>

Kind: feature
Status: ready

## Problem

The problem the user faces, from the user's perspective.

## Solution

The solution, from the user's perspective.

## Behaviors

A numbered list covering every aspect of the feature. Each one is checkable from outside:

1. When <situation>, <actor> can <observable result>.

## Implementation decisions

The modules built or modified, the interfaces that change, schema changes, API contracts, and technical clarifications from the user.

## Testing decisions

What makes a good test here (external behavior, not implementation details), which modules are tested, the seams agreed in step 2, and prior art among the existing tests.

## Out of scope

What this spec deliberately leaves out.

## Further notes

Anything else, including open questions carried over from grilling.

</feature-spec-template>
