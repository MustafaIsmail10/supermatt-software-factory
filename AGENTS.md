This repository is a personal skill set for Claude Code and Codex, forked from SuperMatt. Its product is prose: each skill is `skills/<name>/SKILL.md` plus `agents/openai.yaml` (Codex picker metadata).

## The flow

`grilling` or `research` → `to-spec` → `to-tickets` → `implement` → `pr`

The flow has two independent entries: `grilling` for development, and `research` for research and experiment design. Neither loads the other. Each step is run by the user and stops when its own work is done. Two steps run others. `implement` takes a ticket through build, `review`, and `refactor`, each in its own subagent. `implement-spec` runs `implement` over every ticket of a spec, one subagent per ticket, each on its own `ticket/<slug>/<NN>-<name>` branch with a pull request into `spec/<slug>`. `review` and `refactor` also run on their own.

Three skills run the same tickets with no pull request and no push. `implement-spec-codevo` runs `implement` over every ticket on local stacked branches, has every finding fixed, and records what waits on the user under `## Decisions` in the ticket. `review-ticket-codevo` rebases the next ticket onto `spec/<slug>` and stages its changes there for the user to commit, once per ticket. `finish-spec-codevo` merges `spec/<slug>` into the branch it was cut from.

The flow keeps its files in the repository being worked on, under `.factory/` (`grilling/`, `research/`, `specs/`, `tickets/`), as [references/harnesses.md](./references/harnesses.md) lays out.

The flow skills carry no language rules. [references/languages.md](./references/languages.md) maps a language to its architecture, best-practices, and docs skills, and the flow skills load from that table. Supporting a new language means adding its skills and one row there.

## Rules for a change

Each skill is a directory directly under `skills/`, never nested deeper: Codex rejects nested skills. The plugin ships every skill in `skills/`.

Every skill has an entry in the top-level `README.md` that links its name to its `SKILL.md`.

Every `SKILL.md` is either user-invoked (`disable-model-invocation: true` plus `policy.allow_implicit_invocation: false` in `agents/openai.yaml`) or model-invoked. See [.agents/invocation.md](./.agents/invocation.md).

A skill that loads another skill, tells the user to run one, or leans on a host capability follows [references/harnesses.md](./references/harnesses.md), so it works in both Claude Code and Codex.

A change to how the flow fits together (a step added, renamed, or removed, or a `.factory/` file whose shape changes) updates every skill that reads or writes that file, the README, and this file in the same change.

Record every change to a skill under **Unreleased** in `CHANGELOG.md`, one entry per skill.

To (re)link every skill into the local skill directories (`~/.claude/skills`, `~/.agents/skills`), run `scripts/link-skills.sh`. Each entry is a symlink into this repo. Re-run it after adding, removing, or renaming a skill, and remove the stale links a removal leaves behind.

No em-dashes or en-dashes anywhere in this repo's prose (the pre-commit hook rejects them). Where a sentence reaches for one, rewrite it with a comma, colon, period, parentheses, or a conjunction, whichever the sentence actually wants.
