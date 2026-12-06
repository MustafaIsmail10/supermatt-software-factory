# Credits

The correctness pass, its brief in `ADVERSARIAL.md`, the finding rules (severity, quote the line, the skip list), and the verdict are adapted from [Every](https://every.to)'s [`ce-code-review`](https://github.com/EveryInc/compound-engineering-plugin/tree/main/skills/ce-code-review) skill in the Compound Engineering plugin. `ADVERSARIAL.md` condenses its `references/personas/adversarial-reviewer.md`, with the masked-failure shapes from `references/personas/correctness-reviewer.md`. The surface checks in `ADVERSARIAL.md` condense its security, api-contract, data-migration, and reliability personas, and the sibling-path and stand-in check items come from its maintainability and correctness personas. The test check comes from `references/personas/testing-reviewer.md`, and the additions to the skip list and the quote rule come from `references/subagent-template.md` and `references/diff-scope.md`.

`ce-code-review` is distributed under the MIT License, reproduced in [NOTICE](NOTICE).

The replay and recovery check takes inspiration from [Robert C. Martin's ub-mode](https://github.com/unclebob/ub-mode/blob/57a8bdd28e45ed41900ace0bafa2ff76dd9ed70f/SKILL.md). This skill expresses the check independently.
