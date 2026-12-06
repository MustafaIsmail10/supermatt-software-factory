# Language skills

The flow skills carry no language rules of their own. Find the language of the code the work touches (the modules a ticket names, or the files in the diff), then load and follow the skill in the matching cell through the host's skill mechanism.

| Language | Architecture | Best practices | Docs |
| --- | --- | --- | --- |
| Python | `python-architecture` | `python-best-practices` | `python-google-docstrings` |
| Any other | `codebase-design` | the repo's documented standards (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, linter and formatter config) | the doc style the surrounding code already uses |

- Work that spans languages loads the row of each language it touches.
- Where a repo's own documented standard conflicts with a language skill, the repo wins.
- Name the skills you loaded in your report, so the user can see which rules applied.

To add a language, add its skills under `skills/` and a row here. No flow skill changes.
