# Software factory

A personal skill set for Claude Code and Codex: one flow for research, experiments, and development. Forked from [SuperMatt](https://github.com/svyatov/supermatt), which builds on [mattpocock/skills](https://github.com/mattpocock/skills).

## The flow

```text
grilling (development)  ─┐
                         ├→  to-spec  →  to-tickets  →  implement  →  pr
research (experiments)  ─┘                              └ once per ticket, or implement-spec
```

You run each step yourself, and each one stops when its own work is done. `grilling` and `research` are independent: start from whichever fits the work. `implement` takes a ticket through build, review, fix, and refactor, each in its own sub-agent. `implement-spec` runs it over every ticket of a spec, so you review one pull request per ticket instead of running each ticket yourself.

| Step | What it does | Writes |
| --- | --- | --- |
| [grilling](./skills/grilling/SKILL.md) | For development: interviews you until what you are building, the general how, and how you will check it are all settled. Resumable. | `.factory/grilling/<slug>.md` |
| [research](./skills/research/SKILL.md) | For research and experiments: investigates a question against primary sources and, for an experiment, designs it with you. Resumable. | `.factory/research/<slug>.md` |
| [to-spec](./skills/to-spec/SKILL.md) | Turns a grilling session into a feature spec, or a research design into an experiment spec. | `.factory/specs/<slug>.md` |
| [to-tickets](./skills/to-tickets/SKILL.md) | Splits the spec into small tickets under the language's architecture skill: refactoring first, none over 500 lines. | `.factory/tickets/<slug>/<NN>-<name>.md` |
| [implement](./skills/implement/SKILL.md) | Takes one ticket through build, review, fix, and refactor in sub-agents. P0 and P1 findings are fixed, and the rest are reported for you to pick. | code, the ticket's status, fix, `refactor:`, and `docs:` commits |
| [implement-spec](./skills/implement-spec/SKILL.md) | Runs `implement` over every open ticket of a spec, one sub-agent per ticket. Each ticket gets a branch stacked on the last and a pull request into the spec branch, with the review's fixed and unfixed findings in its body. | `spec/<slug>` and `ticket/<slug>/<NN>-<name>` branches, one pull request per ticket |
| [pr](./skills/pr/SKILL.md) | Pushes the branch and opens the pull request. Never merges. | a pull request |

`.factory/` lives in the repository you are working on and is committed to git.

`implement` runs these two for each ticket, and you can also run them yourself on any ticket, branch, or file:

- [review](./skills/review/SKILL.md): reviews a diff against the ticket, the spec, and the language skills, with extra checks for experiments. Fixes what you pick.
- [refactor](./skills/refactor/SKILL.md): cleans up code without changing behavior, then documents it.

### Without pull requests

The Codevo variant keeps a spec's tickets on local branches and pushes nothing. You review each ticket as staged changes on the spec branch instead of as a pull request:

| Step | What it does | Writes |
| --- | --- | --- |
| [implement-spec-codevo](./skills/implement-spec-codevo/SKILL.md) | Runs `implement` over every open ticket of a spec on local stacked branches, then leaves you on the spec branch. Every finding is fixed, and what needs your decision is recorded in the ticket. | `spec/<slug>` and `ticket/<slug>/<NN>-<name>` branches, a `## Decisions` section in the ticket |
| [review-ticket-codevo](./skills/review-ticket-codevo/SKILL.md) | Rebases the next ticket onto the spec branch, resolves the conflicts, and stages its changes there for you to review and commit. Run it once per ticket. | staged changes on `spec/<slug>` |
| [finish-spec-codevo](./skills/finish-spec-codevo/SKILL.md) | Merges the spec branch into the branch it was cut from and resolves the conflicts. | a merge on the parent branch |

## Invoking a skill

| Host | Form |
| --- | --- |
| Claude Code plugin | `/factory:<name>` |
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

- [diagnosing-bugs](./skills/diagnosing-bugs/SKILL.md): a diagnosis loop for hard bugs and performance regressions.
- [codebase-design](./skills/codebase-design/SKILL.md): vocabulary for designing deep modules.
- [writing-for-agents](./skills/writing-for-agents/SKILL.md): how to write skills and other documents an agent reads.

## Install

In Claude Code, install from this repository:

```text
/plugin install factory --marketplace MustafaIsmail10/supermatt-software-factory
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
