# Software factory

A personal skill set for Claude Code and Codex: one flow for research, experiments, and development. Forked from [SuperMatt](https://github.com/svyatov/supermatt), which builds on [mattpocock/skills](https://github.com/mattpocock/skills).

## The flow

```text
grilling  →  to-spec  →  to-tickets  →  implement  →  review  →  refactor  →  pr
                                        └────── once per ticket ──────┘
```

You run each step yourself, and each one stops when its own work is done.

| Step | What it does | Writes |
| --- | --- | --- |
| [grilling](./skills/grilling/SKILL.md) | Gives you the papers to read, then interviews you until what you are building, the general how, and the results you want are all settled. Resumable. | `.factory/grilling/<slug>.md` |
| [to-spec](./skills/to-spec/SKILL.md) | Turns the session into an experiment or feature spec and deletes the session. | `.factory/specs/<slug>.md` |
| [to-tickets](./skills/to-tickets/SKILL.md) | Splits the spec into small tickets under the language's architecture skill: refactoring first, none over 500 lines. | `.factory/tickets/<slug>/<NN>-<name>.md` |
| [implement](./skills/implement/SKILL.md) | Builds one ticket under the language's best-practices skill, runs the checks, and commits. | code, the ticket's status |
| [review](./skills/review/SKILL.md) | Reviews the ticket's diff against the ticket, the spec, and the language skills, with extra checks for experiments. Fixes what you pick. | fix commits |
| [refactor](./skills/refactor/SKILL.md) | Cleans up the ticket's code without changing behavior, then documents it. | `refactor:` and `docs:` commits |
| [pr](./skills/pr/SKILL.md) | Pushes the branch and opens the pull request. Never merges. | a pull request |

`.factory/` lives in the repository you are working on and is committed to git.

## Invoking a skill

| Host | Form |
| --- | --- |
| Claude Code plugin | `/supermatt:<name>` |
| Claude Code linked skill | `/<name>` |
| Codex | `$<name>` |

## Language skills

The flow skills load a language's rules from [references/languages.md](./references/languages.md). Python is covered today:

- [python-architecture](./skills/python-architecture/SKILL.md): module boundaries, SOLID, Clean Architecture. Used by `to-tickets` and `review`.
- [python-best-practices](./skills/python-best-practices/SKILL.md): typing, errors, testing, tooling. Used by `implement`, `review`, and `refactor`.
- [python-google-docstrings](./skills/python-google-docstrings/SKILL.md): docstrings and comments. Used by `refactor`.

Any other language falls back to [codebase-design](./skills/codebase-design/SKILL.md) and the repository's own documented standards.

## Other skills

User-invoked:

- [commit](./skills/commit/SKILL.md): commit all changes on the current branch.

Model-invoked:

- [research](./skills/research/SKILL.md): investigate a question against primary sources and save the findings as Markdown.
- [diagnosing-bugs](./skills/diagnosing-bugs/SKILL.md): a diagnosis loop for hard bugs and performance regressions.
- [codebase-design](./skills/codebase-design/SKILL.md): vocabulary for designing deep modules.
- [writing-for-agents](./skills/writing-for-agents/SKILL.md): how to write skills and other documents an agent reads.

## Install

In Claude Code, install from this repository:

```text
/plugin install supermatt --marketplace MustafaIsmail10/supermatt-software-factory
```

Or load a working copy as a plugin:

```sh
claude --plugin-dir .
```

Or link every skill into `~/.claude/skills` and `~/.agents/skills`, for Claude Code and Codex:

```sh
scripts/link-skills.sh
```

## License

MIT. See [LICENSE](./LICENSE) and [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md). The original skills are by Matt Pocock and Leonid Svyatov.
