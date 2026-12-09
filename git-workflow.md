# Git workflow

How changes move from a developer machine to production.

## Branches

| Branch    | Purpose                                        | How changes arrive                        |
| --------- | ---------------------------------------------- | ----------------------------------------- |
| `main`    | What is deployed. Always releasable.           | A pull request from `develop`, only       |
| `develop` | Integration: finished work waiting for release | Pull requests from short-lived branches   |
| others    | One piece of work each                         | Branched from `develop`, deleted on merge |

```mermaid
flowchart LR
  A[feat/..., fix/..., chore/...] -- pull request --> B[develop]
  B -- pull request, release --> C[main]
  C -. after a release .-> B
```

Branch names start with what the change is: `feat/`, `fix/`, `chore/`, `docs/`, `ci/`.

## Day to day

1. Start from the latest `develop`: `git switch develop && git pull`, then
   `git switch -c feat/short-name`.
2. Commit in small steps. Before pushing, run `npm run check`.
3. Push the branch and open a pull request **into `develop`**.
4. Merge when the checks are green. Delete the branch.
5. To release, open a pull request from `develop` into `main` and merge it when the
   checks are green.

A fix that cannot wait for the next release still goes through `develop` first, then
straight on to `main` with a release pull request.

## Commit messages

- Start with the kind of change and, when useful, the area: `fix(auth): ...`,
  `feat(ui): ...`, `docs: ...`, `ci: ...`, `chore: ...`.
- No AI tool attribution: no `Co-Authored-By:` trailer for an assistant and no
  "Generated with Claude Code" line, in commits or pull request descriptions.

## What enforces this

Checks that run on every pull request (`.github/workflows/ci.yml`):

| Check                              | Fails when                                                     |
| ---------------------------------- | -------------------------------------------------------------- |
| Lint, typecheck, unit tests, build | Any of them fails, including the public-page browser tests     |
| Migrations and RLS tests           | A migration does not apply or a database rule test fails       |
| Commit messages                    | A commit or the description carries AI tool attribution        |
| Branch flow                        | A pull request into `main` comes from any branch but `develop` |

On a developer machine, `.githooks/pre-push` (installed by `npm install`) refuses a
direct push to `main` or `develop`.

## What does not enforce it yet

GitHub's branch protection and rulesets are not available for this private repository
on the free plan, so nothing on GitHub **blocks** a merge with a red check or a direct
push made with `--no-verify`. The checks above make a wrong merge visible; they cannot
stop it. Real protection needs GitHub Pro on the owner's account or a public repository.

When it becomes available, create one ruleset for `main` and `develop`:

- block deletion and force pushes;
- require a pull request before merging;
- require the four checks in the table above to pass.

The "Branch flow" check then makes "only `develop` can merge into `main`" binding,
because a pull request from any other branch can never satisfy it.
