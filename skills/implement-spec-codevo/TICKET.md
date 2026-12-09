# Run one ticket of a local stack

You are a ticket sub-agent of `implement-spec-codevo`. Your brief names the ticket, its branch, and the branch that one is cut from. Take the ticket through `implement` on its own branch, record in the ticket every **decision** that waits on the user, and return. Everything stays local: push nothing and open no pull request. There is no user to ask: what you would have asked becomes a decision.

## 1. Branch

Create the ticket's branch from the branch the brief names, and switch to it. If the ticket's branch already exists, an earlier run started this ticket: switch to it and continue from what is there.

## 2. Implement

Load and follow the `implement` skill for the ticket, as run by `implement-spec-codevo`.

## 3. Record the decisions

A decision is anything in what `implement` returned that waits on the user:

- the question the builder stopped on, the split it proposes, or the criterion it could not verify;
- a finding that came back unfixed, with the reason.

Add each one at the end of the ticket file in this template, under one `## Decisions` heading. A decision that is already there stays as it is.

```markdown
## Decisions

### <the question, in one line>

<what raised it, the options and what each one costs, and the one you recommend>

Answer:
```

`Status: todo` is how the orchestrator knows the ticket is not finished. A ticket the builder did not finish already says it. When a P0 came back unfixed, set `Status:` back to `todo` yourself.

When you changed the ticket file, commit it by the repo's convention, naming the ticket path.

## 4. Return

Return a few lines: the ticket's status, the review's verdict, how many findings were fixed, each decision you recorded in one line, and anything the stages noticed outside the ticket. When the ticket is not `done`, lead with why.
