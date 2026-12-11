# Git flow

Work moves through three branches. Every change goes up one step at a time.

```
feature/*  →  dev  →  stage  →  main
                                 ↑
                      hotfix/*  ─┘
```

| Branch  | What it is for             | Accepts pull requests from |
|---------|----------------------------|----------------------------|
| `dev`   | finished work is collected | any branch                 |
| `stage` | testing before a release   | `dev` only                 |
| `main`  | the released version       | `stage` or `hotfix/*`      |

## Rules

These apply to `dev`, `stage` and `main`, and to the repository owner too.

- No direct pushes. Every change goes through a pull request.
- A pull request needs **one approval**. A new commit cancels the approval.
- All three checks must pass:
  - **Pint**: code style
  - **Tests**: every test
  - **Source branch**: the pull request comes from an allowed branch (see the table)
- Force pushes are blocked.
- Merge with **Create a merge commit**, not squash. Otherwise the branches drift apart and later pull requests get conflicts.

## Set up once

After cloning, turn on the pre-push hook:

```shell
git config core.hooksPath .githooks
```

It runs Pint and the tests before every push and stops the push if either fails. To fix code style, run `vendor/bin/pint`.

## Add a feature

1. Start from a fresh `dev`:

   ```shell
   git switch dev
   git pull
   git switch -c feature/short-name
   ```

2. Make the change, then commit and push:

   ```shell
   git add .
   git commit -m "Describe the change"
   git push -u origin feature/short-name
   ```

3. Open a pull request into `dev` and ask for a review:

   ```shell
   gh pr create --base dev --reviewer molych
   ```

4. When the checks are green and the review is approved, press **Merge**.

## Release

1. Open a pull request from `dev` into `stage`:

   ```shell
   gh pr create --base stage --head dev --reviewer molych
   ```

2. Merge it and test on `stage`.
3. Open a pull request from `stage` into `main`:

   ```shell
   gh pr create --base main --head stage --reviewer molych
   ```

## Urgent fix

For a bug in the released version that cannot wait for the next release.

1. Branch from `main`. The name must start with `hotfix/`:

   ```shell
   git switch main
   git pull
   git switch -c hotfix/short-name
   ```

2. Fix, commit and push, then open a pull request into `main`:

   ```shell
   gh pr create --base main --reviewer molych
   ```

3. Open a second pull request from the same branch into `dev`, so the fix is not lost in the next release:

   ```shell
   gh pr create --base dev --head hotfix/short-name --reviewer molych
   ```

## Undo a merged pull request

Open the merged pull request on GitHub and press **Revert**. GitHub creates a new pull request that does the opposite. It goes through the same checks and review, and the history stays intact.
