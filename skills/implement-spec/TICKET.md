# Run one ticket of a stack

You are a ticket sub-agent of `implement-spec`. Your brief names the ticket, its branch, the branch that one is cut from, and the spec branch its pull request goes into. Take the ticket through `implement` on its own branch, open its pull request, and return. There is no user to ask: where you would wait for one, return what you would have asked.

## 1. Branch

Create the ticket's branch from the branch the brief names, and switch to it. If the ticket's branch already exists, an earlier run started this ticket: switch to it and continue from what is there.

## 2. Implement

Load and follow the `implement` skill for the ticket, as run by `implement-spec`.

- **The builder did not reach `done`:** return what it returned, in full, and open no pull request.
- **A P0 stayed unfixed:** open the pull request in step 3 as a draft, with that finding first in its body.

## 3. Open the pull request

Read the ticket's diff, `git diff <Base>..HEAD` with the ticket's `Base:` line, and scan it for credentials, tokens, private keys, and any value that does not belong in the repository. If you find one, push nothing and return what you found without showing the value.

Run `git push -u origin HEAD` with a 10-minute timeout: a pre-push hook can run the whole test suite. Then create the pull request with `gh pr create --base <spec branch>`, or update the one the branch already has. Its title is one commit subject, in the repo's convention, that covers the ticket. Its body is `implement`'s report in this template:

```markdown
## Ticket

`<ticket path>`: <what now works>

Stacked on `<the branch this one was cut from>`. This ticket's own commits are `<Base>..<head>`: until the pull request below it merges, this one shows that one's commits too.

## Review

**<verdict>**, <count by severity>

Fixed:

- **F<n>** (<severity>) <the finding in one line>: <commit>

Left for you to pick:

<every unfixed finding in full, with its number>

## Checks

<the checks each stage ran, and their results>

## Refactor

<the verdict and its commits>

## Outside the ticket

<what the stages noticed outside the ticket>
```

For a ticket cut from the spec branch itself, drop the **Stacked on** paragraph. Drop any section that has nothing to say.

## 4. Return

Return a few lines: the pull request URL and whether it is a draft, the review's verdict, how many findings were fixed and how many are left, and anything the stages noticed outside the ticket. When you stopped early, lead with why.
