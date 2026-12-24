# Git workflow

How a change reaches production.

## Branches

| Branch    | Purpose                           | How changes arrive                        |
| --------- | --------------------------------- | ----------------------------------------- |
| `main`    | What is live                      | A pull request from `develop`, only       |
| `develop` | Finished work waiting for release | Pull requests from short-lived branches   |
| others    | One piece of work each            | Branched from `develop`, deleted on merge |

```mermaid
flowchart LR
  A["feat/…, fix/…, docs/…"] -- pull request --> B[develop]
  B -- "pull request: release" --> C[main]
  C --> D[Checks] --> E[Deploy] --> F[Tag and GitHub release]
```

## Day to day

1. `git switch develop && git pull`, then `git switch -c feat/short-name`.
2. Commit in small steps. Run `npm run check` before pushing.
3. Open a pull request **into `develop`**. GitHub suggests `main` as the base, so change it.
4. Merge when the checks are green, and delete the branch.

An urgent fix takes the same path: `develop` first, then straight on to `main`.

## Releases

1. On a branch, raise the version in `package.json` and `package-lock.json`
   (`npm version minor --no-git-tag-version`) and describe it in `CHANGELOG.md`. Merge it into
   `develop`.
2. Apply new database migrations ([deployment.md](deployment.md#releasing-an-update)).
3. Open a pull request from `develop` into `main` and merge it.
4. Once the deployment succeeds, the workflow tags the commit `vX.Y.Z` and publishes a GitHub
   release with the changelog entry. If the version already has a tag, nothing happens.

| Raise  | When                                                      |
| ------ | --------------------------------------------------------- |
| Last   | Only fixes: 1.0.0 → 1.0.1                                 |
| Middle | A new feature: 1.0.0 → 1.1.0                              |
| First  | Something existing stops working as before: 1.0.0 → 2.0.0 |

## Commit messages

- Start with the kind of change, and the area when useful: `fix(auth): …`, `feat(ui): …`,
  `docs: …`, `ci: …`, `chore: …`.
- No AI tool attribution in commits or pull request descriptions.

## Checks

| Check                              | Fails when                                                     |
| ---------------------------------- | -------------------------------------------------------------- |
| Lint, typecheck, unit tests, build | One of them fails, or the public-page browser tests do         |
| Migrations and RLS tests           | A migration does not apply or a database rule test fails       |
| Commit messages                    | A commit or the description carries AI tool attribution        |
| Branch flow                        | A pull request into `main` comes from any branch but `develop` |
| Browser tests with Supabase        | A signed-in journey fails. Runs when `E2E_SUPABASE` is `true`  |

`.githooks/pre-push`, installed by `npm install`, refuses a direct push to `main` or `develop`.

A red check does not block a merge by itself. Add a GitHub ruleset for `main` and `develop`
that requires a pull request and these checks, and blocks force pushes. Rulesets need a public
repository or a paid plan.
