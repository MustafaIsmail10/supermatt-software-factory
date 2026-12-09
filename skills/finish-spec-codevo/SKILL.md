---
name: finish-spec-codevo
description: "Merge a spec branch into the branch it was cut from and resolve the conflicts. Local only: nothing is pushed."
argument-hint: "[spec slug]"
disable-model-invocation: true
license: MIT
---

Merge the **spec branch** into its **parent**, the branch `implement-spec-codevo` cut it from, then stop on the parent. The merge stays local: pushing and deleting branches are the user's call.

1. **Find the spec and its parent.** With a slug, the spec branch is `spec/<slug>`. With no argument, it is the current branch. On any other branch, ask which spec. Read the parent with `git config branch.spec/<slug>.codevo-parent`. When nothing is recorded, ask the user for it.
2. **Check that the spec is whole.** Stop if `git status --porcelain` prints anything, and say what is there: a ticket staged by `review-ticket-codevo` may still be waiting for its commit. If a ticket is still `todo` on the spec branch, name it and ask whether to merge without it.
3. **Merge.** Switch to the parent and run `git merge spec/<slug>`. When the merge makes a commit, write its message in the repo's convention and pass it with `-m`: a commit-msg hook can reject git's default one.
4. **Resolve the conflicts.** Read both sides before you edit, and keep what each side set out to do. When the two cannot both hold, ask the user which one wins, and leave the merge open until they answer.
5. **Check.** Unless the merge was a fast-forward, run the repository's full checks and read their output: the two branches have never run together. Fix what the merge broke, inside the merge commit while it is still open, otherwise in a commit of its own.
6. **Report** the merge commit or the fast-forward, each conflict with its `file:line` and how you resolved it, and the result of the checks. Then list the branches left behind, `spec/<slug>` and every `ticket/<slug>/*`, with the commands that delete them: `git branch -d spec/<slug>` and `git branch -D <ticket branches>`.
