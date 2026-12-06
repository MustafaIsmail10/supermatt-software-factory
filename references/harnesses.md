# Host contract

Two hosts load this tree: Claude Code and Codex. Use this contract whenever a skill loads another skill, asks the user to run one, or depends on a host capability.

## Invocation

| Host | Human invocation |
| --- | --- |
| Claude Code plugin | `/supermatt:<name>` |
| Claude Code linked skill | `/<name>` |
| Codex | `$<name>` |

Preserve arguments after the skill name. When a skill tells the user to run another one, it gives the form for the current host.

For model-side composition, **load and follow the `<name>` skill through the host's skill mechanism**. If the host has no model-side skill loader, read the installed `skills/<name>/SKILL.md`. Stop with a precise message if neither path exists. Never silently skip a dependency.

Only model-invoked skills can be dependencies. When a user-invoked skill is the next step, tell the user to run it.

## Capability fallbacks

Use the host's native question, approval, subagent, file-writing, web-search, and background mechanisms when available. Otherwise:

- ask questions and request approval in chat;
- run independent work in a fresh session where possible;
- state the exact gap when no fresh context or no web search is available.

A parent-context simulation is not an independent subagent.

## The `.factory/` directory

The flow keeps its files in the repository it works on, committed to git:

| Path | Written by | Holds |
| --- | --- | --- |
| `.factory/grilling/<slug>.md` | `grilling` | One resumable session: reading list, settled decisions, open questions. `to-spec` deletes it once the spec holds its decisions. |
| `.factory/specs/<slug>.md` | `to-spec` | One experiment or feature spec. |
| `.factory/tickets/<slug>/<NN>-<name>.md` | `to-tickets` | One ticket per file, numbered in dependency order. |

`<slug>` is one short kebab-case name per piece of work, the same in all three places.
