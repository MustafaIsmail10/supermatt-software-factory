---
name: review
description: "Review the changes of a ticket or branch against the ticket, the spec, and the language's skills, report findings, and fix the ones the user picks. Use when the user asks to review a ticket, a diff, or a branch, or when `implement` hands over a ticket for its review or fix stage."
argument-hint: "[ticket path, spec slug, or fixed point such as a commit or branch]"
metadata:
  credits-skill: ce-code-review
  credits-author: Every
  credits-url: "https://github.com/EveryInc/compound-engineering-plugin/tree/main/skills/ce-code-review"
license: MIT
---

Review a change, report what is wrong with it, and change nothing until the user picks what to fix.

**Run by `implement`.** `implement` runs this skill in sub-agents, where there is no user to ask, and its brief stands in for the user's pick. Asked for the report, do steps 1 to 3 and return the report whole, without the closing question. Asked to fix named findings, do step 4 on exactly those, and return each with the commit that fixed it or the reason it stays unfixed. Either way, name no next step.

## 1. Pin the diff

Find the fixed point:

- A ticket path: its `Base:` line.
- A slug: the `Base:` of the most recently finished ticket in `.factory/tickets/<slug>/`.
- A commit, branch, or tag: that.
- Nothing: the most recently finished ticket whose `Base:` is an ancestor of `HEAD`. With no such ticket, the merge-base with the default branch.

Name the fixed point and the ticket in one line. Confirm it resolves (`git rev-parse`) and write the diff to a file in a fresh `mktemp -d` directory: `git diff <fixed-point>`, plus every untracked file. Read the diff from that file, in full: a diff printed to the terminal can be shortened. Stop on an empty diff.

Read the ticket and the spec sections it points to. With no ticket, the review has no spec part: say so.

## 2. Review

This context may have written the code, and then it shares the code's blind spots. When it did and a sub-agent is available, run this step in one sub-agent with the diff file, the ticket, the spec, and this skill, and no summary of the implementation. Without sub-agents, review it yourself and say that no independent reader was available.

Make four passes over the diff:

1. **Ticket and spec.** Is every acceptance criterion met by code that exists, not by a claim? Does the change contradict a decision in the spec? Does it build anything the ticket did not ask for? For a `refactor` ticket, did behavior or a test change?
2. **Correctness.** Read [ADVERSARIAL.md](ADVERSARIAL.md) and try to break the change the way it describes. Check that each test would fail if the behavior it names broke.
3. **Language.** Load the **Architecture** and **Best practices** skills for the diff's language from [the language table](../../references/languages.md) and check the changed code against them.
4. **Experiment validity**, when the spec's `Kind` is `experiment`:
   - **Leakage:** does any test or validation data reach training, preprocessing statistics, model selection, or early stopping?
   - **Fair baseline:** does every baseline get the same data, splits, preprocessing, tuning budget, and seeds as the method?
   - **Metric:** is each metric computed exactly as the spec defines it, over the right split, with the right averaging?
   - **Reproducibility:** are seeds set and recorded, and is the full configuration saved with each result?
   - **Results:** is everything the spec's **Results plan** names recorded, in the place and format it names?
   - **Silent failure:** can a run finish and report a number after a NaN, an empty batch, a skipped sample, or a swallowed exception?
   - **Honest reporting:** was any run dropped, rerun, or tuned after seeing the test result?

## 3. Report

Number the findings `F1`, `F2`, and so on, most severe first. Each one gives its severity, its `file:line` with the line quoted, what a user or a result suffers, the input or state that triggers it, and one fix.

- **P0**: wrong results, lost data, or a security hole. For an experiment, anything that makes the reported number untrustworthy is P0.
- **P1**: wrong behavior in normal use, or an unmet acceptance criterion.
- **P2**: a real problem with limited reach, or a break from the language skills.
- **P3**: minor.

Before you report a finding, open the code and confirm it. Drop what you cannot confirm. Skip:

- code the diff did not change, unless the diff makes it newly relevant;
- a problem a caller, guard, or framework default already handles;
- anything a linter, formatter, or type checker enforces;
- "consider adding X" with no concrete failure the diff makes reachable;
- choices the ticket or spec marks as intentional.

Zero findings is a valid report: say so in one line.

End with a one-line count by severity and the verdict: **Not ready** with any P0, **Ready with fixes** with any P1, otherwise **Ready**. Then ask the user which findings to fix, and recommend a set.

## 4. Fix what the user picks

Fix only the findings the user names. A fix that changes behavior gets a test first. Run the repository's full checks, read the output, and commit the fixes by the repo's convention, naming the ticket path. Then report each picked finding with the commit that fixed it, and name the next step: `/refactor` in Claude Code (`/factory:refactor` from the plugin) or `$refactor` in Codex.
