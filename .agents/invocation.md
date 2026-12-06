# Skill invocation

Every `SKILL.md` is either user-invoked or model-invoked. The human syntax, model-side composition, and capability fallbacks for Claude Code and Codex are defined in [`references/harnesses.md`](../references/harnesses.md).

## Invocation policy

- **User-invoked**: set `disable-model-invocation: true` in `SKILL.md` and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`. Keep the `description` human-facing and omit trigger lists.
- **Model-invoked**: omit both fields. Keep the `description` model-facing and include the distinct triggers that justify automatic discovery.

Every skill carries `agents/openai.yaml` beside its `SKILL.md`. It holds Codex picker metadata and the paired explicit-only policy. Keep both files in sync.

## Dependencies

An operative dependency says: **load and follow the `<name>` skill through the host's skill mechanism**. Never use a deep cross-skill file reference or silently skip a dependency.

Only model-invoked skills can be dependencies. When a user-invoked skill is the next step, tell the human to run it with the form from the harness contract. The language skills are reached through [`references/languages.md`](../references/languages.md), never named directly in a flow skill.
