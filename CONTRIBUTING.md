# Contributing to Fedisound

Fedisound is at the concept stage: the repo holds thinking, not a running system.
The point of this document is that two people can work on it in parallel without
overwriting each other's thread.

## Ground rules

- **`main` is the agreed-upon state.** Anything on `main` is something both of us
  have read. Nothing lands there directly.
- **Every change goes through a pull request**, including documentation and
  half-formed ideas. A PR is the discussion, not a formality.
- **Disagreement stays in the PR.** If we don't converge, the PR stays open —
  don't merge over an unresolved objection, and don't quietly rewrite the other
  person's section on `main`.

## Workflow

1. Sync before you start:
   ```bash
   git checkout main && git pull
   ```
2. Branch off `main`:
   ```bash
   git checkout -b <type>/<short-description>
   ```
3. Commit as you go, push, open a PR against `main`.
4. Get one approval from the other person, then merge.

### Branch naming

| Prefix    | Use for                                                |
|-----------|--------------------------------------------------------|
| `spec/`   | Design documents, API shapes, schemas                   |
| `feat/`   | Actual implementation                                   |
| `docs/`   | README and prose changes                                |
| `chore/`  | Tooling, repo config, housekeeping                      |

Examples: `spec/artist-api`, `spec/signed-tokens`, `feat/proxy-node`.

### Commit messages

One line, imperative, lowercase, no trailing period — matching what's already in
the log:

```
spec the self-hosted artist API endpoints
```

Add a body when the *why* isn't obvious from the diff. Rejected alternatives are
worth writing down; at this stage the reasoning is the deliverable.

## Reviewing

Since we're two people, review is a conversation rather than a gate. Useful things
to push back on:

- Does this lock in a decision we haven't actually made yet?
- Does it contradict something else in the repo?
- For specs: is it concrete enough that someone could implement it without asking
  a follow-up question?

Approve when you'd be comfortable building on top of it. "Looks fine, but I'd do X
differently" is a comment, not a block — say which one you mean.

## Specs

Design documents live in `docs/` as `docs/<topic>.md`. A spec should state what
problem it solves, the decision, and what was deliberately left out. If a question
is still open, mark it inline:

```markdown
> **Open:** do tokens survive a proxy node restart, or is re-issuance cheap enough?
```

Open questions in a merged spec are fine — pretending they're resolved is not.

## Scope

The next steps in the [README](README.md) are the current scope. If you want to
work on something outside it, open an issue first so it doesn't turn into a
surprise PR.
