# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

AGENTS.md, imported above, is the single source of truth for the flow and for what a change must satisfy. This file adds only the commands and the map.

## Commands

There is no package manifest and no build.

```sh
brew install lefthook betterleaks && lefthook install   # once: enables the git hooks
claude --plugin-dir .                                    # load the working copy as a plugin
scripts/link-skills.sh                                   # or link the skills for Claude Code and Codex

# Full gate: CI and the pre-push hook run these
claude plugin validate --strict . && claude plugin validate --strict ./skills
sh tests/link-skills.test.sh
```

- The `commit-msg` hook accepts only `feat|fix|docs|chore|ci|refactor` as Conventional Commit types.
- The pre-commit hook rejects en dashes as well as em dashes in staged files.
- Skill prose has no unit tests. A behavior change is evidenced by running the skill on real work.

## Architecture

**The product is prose.** Each skill is `skills/<name>/SKILL.md` plus `agents/openai.yaml` (Codex picker metadata and invocation policy, kept in sync with the frontmatter). Other files beside a `SKILL.md` are references it points to.

**One tree, two hosts.** Claude Code and Codex load the same `skills/` directory through `.claude-plugin/` and `.agents/plugins/marketplace.json`. `references/harnesses.md` is the contract for per-host invocation syntax, loading another skill, capability fallbacks, and the `.factory/` layout. Read it before editing how a skill calls another skill or asks the user to run one.

**The flow is skills joined by files.** `grilling` writes `.factory/grilling/<slug>.md` and `research` writes `.factory/research/<slug>.md`. `to-spec` turns either into `.factory/specs/<slug>.md`, and `to-tickets` writes `.factory/tickets/<slug>/<NN>-<name>.md`. `implement` records a `Base:` commit in the ticket, then runs the build (`skills/implement/BUILD.md`), `review`, and `refactor` in subagents, which read their diff from that line. `implement-spec` runs `implement` once per ticket in a subagent (`skills/implement-spec/TICKET.md`), on stacked `ticket/<slug>/<NN>-<name>` branches with pull requests into `spec/<slug>`. `implement-spec-codevo` (`skills/implement-spec-codevo/TICKET.md`), `review-ticket-codevo`, and `finish-spec-codevo` are the local variant of that stack, with no pull request: they are joined by the ticket's `Status:` and `Base:` lines, its `## Decisions` section, and the parent branch recorded in `git config branch.spec/<slug>.codevo-parent`. A change to one of these file shapes touches every skill that reads it.

**Language rules live outside the flow.** `references/languages.md` maps a language to its architecture, best-practices, and docs skills. The flow skills name the column they need and never a language skill directly.
