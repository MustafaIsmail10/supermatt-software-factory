---
name: pr
description: "Push the branch and open a pull request whose body shows a summary diagram, before/after evidence, and merge danger. Never merges."
argument-hint: "[title hint]"
disable-model-invocation: true
metadata:
  credits-skill: show-me
  credits-author: Dex Horthy
  credits-organisation: Humanlayer
  credits-url: "https://github.com/humanlayer/skills/tree/main/plugins/show-me/skills/show-me"
license: MIT
---

Push the current branch and open a pull request for it, then stop. Never merge it, and never commit onto the default branch.

1. Run `git status --short --branch`, `git log --oneline origin/HEAD..HEAD`, and `git diff origin/HEAD...HEAD`, and read the whole diff and every untracked file before writing anything. Read the tickets the commits name and their spec.
2. Scan the working changes, untracked files, and every outgoing commit for credentials, tokens, private keys, and any value that does not belong in this repository. If you find one, stop, push nothing, and report it without showing the value.
3. On the default branch, create a branch named by the repo's convention first. Commit any uncommitted work by the repo's convention, staging explicit paths instead of `git add -A`. That includes the `.factory/` files for this work.
4. Run `git push -u origin HEAD` with a 10-minute timeout: a pre-push hook can run the whole test suite.
5. Create the pull request with `gh pr create`, or update the one this branch already has. The title is one commit subject, in the repo's convention, that covers the whole branch. Use the repository's pull request template when it has one, otherwise the template below. Link the spec and the tickets the branch finishes by their `.factory/` paths.
6. Report the pull request URL and stop. Merging is the user's call.

Use this template for the PR body:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge danger

**Door:** <one-way or two-way>

<optional: description>

**Blast radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip all preambles and keep prose brief. Use the user's domain language, from the spec and from `GLOSSARY.md` where the repo has one.

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage>            // apps/example/src/routes/session.tsx
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton />   // packages/ui
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries a reviewer needs to understand the change.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

For an experiment, the evidence is the result: the numbers from the spec's **Results plan** next to the baseline and the success criterion, with the command and commit that produced them.

Concrete evidence that the change works. Show a before and after when both were captured. For a rewrite, preserve the supplied evidence and its limits; rewriting the description does not establish that checks ran. If a before state or executable check is unavailable or not applicable, say which evidence is missing and why, report only observed results, and leave the verification gap explicit.

Screenshots are S-tier, when the environment is set up for it and the change is visual.

Execution-based evidence is A-tier. Report the actual test commands, results, and checked revision. A failing-before/passing-after claim needs observations of both runs. Pseudocode may explain the tested behavior when labeled illustrative; it is not an executed test or proof of a result.

### Merge danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.
