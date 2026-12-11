# Git flow

This page explains how a change gets from your computer to the released version: which branches exist, what is checked, who approves, and what to do when something goes wrong.

1. [The idea](#1-the-idea)
2. [Branches](#2-branches)
3. [Rules on protected branches](#3-rules-on-protected-branches)
4. [Automatic checks](#4-automatic-checks)
5. [Set up once](#5-set-up-once)
6. [A feature from start to finish](#6-a-feature-from-start-to-finish)
7. [Code review](#7-code-review)
8. [Merge conflicts](#8-merge-conflicts)
9. [Release](#9-release)
10. [Hotfix](#10-hotfix)
11. [Rolling back](#11-rolling-back)
12. [Common problems](#12-common-problems)
13. [Cheat sheet](#13-cheat-sheet)

## 1. The idea

Nobody changes the released code directly. A change is made in its own branch, checked by a robot, reviewed by a person, and then moved up one step at a time:

**your branch → `dev` → `stage` → `main`**

```text
feature/*  ──PR──▶  dev  ──PR──▶  stage  ──PR──▶  main
                     ▲                              ▲
                     └──PR──────  hotfix/*  ──────PR┘
```

Every arrow is a **pull request** (PR): a request to merge one branch into another. It shows what changed and cannot be merged until the checks pass and a reviewer approves it.

## 2. Branches

### Permanent branches

These three always exist, and nobody writes to them directly.

| Branch  | What it holds                                    | Gets changes from      |
|---------|--------------------------------------------------|------------------------|
| `dev`   | All finished work. New branches start here.      | any branch             |
| `stage` | A release candidate that is being tested.        | `dev` only             |
| `main`  | The released version. It must always work.       | `stage` or `hotfix/*`  |

#### What happens in `dev`: finished work is collected

- Every new task starts with a branch created from `dev`.
- Changes arrive only through a pull request.
- Before the merge, GitHub runs the checks and a reviewer approves.
- Changes from different tasks meet here for the first time, so this is where conflicts show up.

#### What happens in `stage`: the rehearsal before a release

- It accepts changes only from `dev`.
- When enough finished work has collected in `dev`, open a pull request from `dev` into `stage`.
- After the merge, check the project by hand: does it open, does everything work together?
- Found a bug? Do not fix it here. Make a `fix/…` branch into `dev` and move it up again.

#### What happens in `main`: the released version

- It accepts only `stage` or a `hotfix/…` branch.
- It must always work.
- Only what was already checked on `stage` gets here. The one exception is a hotfix.

### Temporary branches

You create one for each task and stop using it after the merge.

| Name         | When to use it                         | Starts from | Merges into        |
|--------------|----------------------------------------|-------------|--------------------|
| `feature/…`  | something new                          | `dev`       | `dev`              |
| `fix/…`      | a bug that can wait for the next release | `dev`     | `dev`              |
| `revert/…`   | undoing an earlier change              | `dev`       | `dev`              |
| `hotfix/…`   | a bug in `main` that cannot wait       | `main`      | `main`, then `dev` |

Write the name in lowercase English with hyphens, and say what the branch does: `feature/post-search`, `fix/login-error`.

### Conditions for a feature branch

Use `feature/…` when you add something new that can wait for the next release.

- It starts from an up-to-date `dev` and merges only into `dev`.
- One branch, one task.
- New behaviour comes with tests.
- The pull request has **no more than 1000 changed lines**. Split a bigger task into several pull requests.
- It is merged only with green checks and one approval.
- After the merge, the branch is not used again. The next task gets a new one.

### Conditions for a hotfix branch

Use `hotfix/…` **only** when the released version is broken and cannot wait for a normal release. For example:

- the site does not open
- users cannot log in
- there is a security hole

A new feature, a cleanup or a small bug is **not** a hotfix. Use `feature/…` or `fix/…` for those.

- It starts from `main`, not from `dev`.
- The name must start with `hotfix/`, otherwise the **Source branch** check blocks the pull request into `main`.
- It contains only the fix, as small as possible, with a test that shows the bug is gone.
- It needs the same checks and approval as any other change. Urgent does not mean unchecked.
- It is merged into `main` **and then into `dev`**, so the next release does not bring the bug back.

## 3. Rules on protected branches

These apply to `dev`, `stage` and `main`, **including the repository owner**.

| Rule                              | What it means for you                                            |
|-----------------------------------|------------------------------------------------------------------|
| A pull request is required        | `git push` straight to these branches is rejected.               |
| One approval is required          | You cannot approve your own PR. Someone else has to.             |
| New commits cancel the approval   | If you push after the approval, ask for a new review.            |
| All required checks must pass     | The **Merge** button stays disabled while a check is red.        |
| No force push, no deletion        | The history of these branches cannot be rewritten.               |

Team agreement: a pull request has **no more than 1000 changed lines** (added plus removed). GitHub does not block this, so check the size before asking for a review.

When merging, always choose **Create a merge commit**, not squash or rebase. The same commits then exist in all three branches, and the next release does not run into false conflicts.

## 4. Automatic checks

GitHub Actions runs these on every pull request.

| Check           | What it looks for                                  | Run it yourself                    | If it fails                          |
|-----------------|----------------------------------------------------|------------------------------------|--------------------------------------|
| **Pint**        | code style                                         | `vendor/bin/pint --test`           | `vendor/bin/pint` fixes it; commit   |
| **Tests**       | every test passes                                  | `php artisan test`                 | fix the code or the test             |
| **PHPStan**     | type errors and calls to things that do not exist  | `vendor/bin/phpstan analyse`       | fix the reported lines               |
| **Source branch** | the PR comes from an allowed branch (section 2)  | —                                  | change the base branch of the PR     |

PHPStan is added by pull request [#11](https://github.com/Aratornv1/dev-journal-/pull/11) and works once that is merged.

To see why a check failed, open the PR and click **Details** next to the red check.

## 5. Set up once

```shell
git clone https://github.com/Aratornv1/dev-journal-.git
cd dev-journal-
composer install
cp .env.example .env
php artisan key:generate
git config core.hooksPath .githooks
```

The last line turns on the **pre-push hook**. Before every `git push` it runs the same code checks as GitHub, and cancels the push if one fails. You find out about a mistake in seconds, before anyone else sees it.

## 6. A feature from start to finish

The example adds a search to the blog.

### Step 1. Start from a fresh `dev`

```shell
git switch dev
git pull
git switch -c feature/post-search
```

`git pull` brings in what others merged. The last command creates your branch and moves you onto it.

### Step 2. Make the change

Write the code and its tests. Check where you are and what changed:

```shell
git status
git diff
```

### Step 3. Commit

```shell
git add app routes tests
git commit -m "Add post search"
```

- `git add` chooses which files go into the commit. Never add `.env` or other secrets.
- A message says what the commit does, starting with a verb: `Add post search`, `Fix the login error`.
- Several small commits are easier to review than one large one.

### Step 4. Push

```shell
git push -u origin feature/post-search
```

The pre-push hook runs first. `-u` is needed only the first time; later `git push` is enough.

### Step 5. Open a pull request

```shell
gh pr create --base dev --title "Add post search" --body "Adds a search box to the blog." --reviewer molych
```

Or on GitHub: **Pull requests → New pull request**, set **base** to `dev`, and pick a reviewer on the right.

In the description, say what changed, why, and how to check it.

### Step 6. Wait for the checks and the review

```shell
gh pr checks
gh pr view --web
```

### Step 7. Merge

When the checks are green and the PR is approved, press **Merge pull request** (Create a merge commit).

### Step 8. Update your computer

```shell
git switch dev
git pull
```

### Where the feature is after each step

The merge into `dev` is not the end. The feature reaches `main` only with a [release](#9-release).

| What you did          | `feature/post-search` | `dev` | `stage` | `main` |
|-----------------------|:---------------------:|:-----:|:-------:|:------:|
| Committed             | ✅                    |       |         |        |
| Merged into `dev`     | ✅                    | ✅    |         |        |
| Merged into `stage`   | ✅                    | ✅    | ✅      |        |
| Merged into `main`    | ✅                    | ✅    | ✅      | ✅     |

## 7. Code review

### If you are the author

1. Read your own changes in the **Files changed** tab before asking for a review.
2. If the reviewer asks for changes, fix them in the same branch, commit and push. The PR updates by itself.
3. Press the **re-request review** button (🔄) next to the reviewer's name.

### If you are the reviewer

1. Open the **Files changed** tab. Click **+** next to a line to comment on it.
2. Press **Review changes** and choose:
   - **Approve**: it can be merged
   - **Request changes**: something has to be fixed first
   - **Comment**: a note without a decision

## 8. Merge conflicts

A conflict happens when your branch and `dev` changed the same lines. GitHub then shows *This branch has conflicts*.

```shell
git switch feature/post-search
git fetch origin
git merge origin/dev
```

Git lists the files with conflicts. In each one you will see:

```text
<<<<<<< HEAD
your version
=======
the version from dev
>>>>>>> origin/dev
```

Keep the correct code, delete the three marker lines, then:

```shell
php artisan test
git add path/to/the/file
git commit
git push
```

## 9. Release

A release moves everything in `dev` to `main`, with a testing step between them.

1. Open a PR from `dev` into `stage`:

   ```shell
   gh pr create --base stage --head dev --title "Release to stage" --body "What is in this release." --reviewer molych
   ```

2. After approval, merge it.
3. Test the `stage` version. If you find a bug, fix it with a `fix/…` branch into `dev`, then repeat step 1.
4. Open a PR from `stage` into `main`:

   ```shell
   gh pr create --base main --head stage --title "Release to main" --body "What is in this release." --reviewer molych
   ```

5. After approval, merge it.

## 10. Hotfix

Use it only when the released version is broken and cannot wait for a normal release.

1. Branch from `main`, not from `dev`:

   ```shell
   git switch main
   git pull
   git switch -c hotfix/login-crash
   ```

2. Fix the bug, commit and push.
3. Open a PR into `main`:

   ```shell
   gh pr create --base main --reviewer molych
   ```

4. After it is merged, open a second PR **from the same branch into `dev`**. Without it, the next release brings the bug back.

   ```shell
   gh pr create --base dev --head hotfix/login-crash --reviewer molych
   ```

## 11. Rolling back

Rolling back never deletes history. `git revert` adds a new commit that does the opposite of an old one, and it goes through a pull request like any other change.

### In `dev`

The easy way: open the merged PR on GitHub and press **Revert**.

The same by hand:

```shell
git switch dev
git pull
git log --first-parent --oneline        # find the merge commit, for example abc1234
git switch -c revert/post-search
git revert -m 1 abc1234
git push -u origin revert/post-search
gh pr create --base dev --reviewer molych
```

`-m 1` means: go back to how the target branch looked before the merge. To undo several merges, revert them from the newest to the oldest.

### In `stage`

Revert in `dev`, then make a release PR from `dev` into `stage`. The **Revert** button does not work here, because `stage` accepts pull requests only from `dev`.

### In `main`

If it can wait, revert in `dev` and release as usual. If it cannot, use a hotfix branch:

```shell
git switch main
git pull
git switch -c hotfix/revert-post-search
git revert -m 1 abc1234
git push -u origin hotfix/revert-post-search
gh pr create --base main --reviewer molych
```

Then open the same branch into `dev` too.

### Bringing the change back

Merging the old branch again does nothing, because Git thinks those commits are already there. Revert the revert instead.

## 12. Common problems

| What you see | Why | What to do |
|---|---|---|
| `fatal: not a git repository` | You are in the wrong folder. | `cd` into the project folder. |
| `Permission ... denied` and error `403` | Git is using a GitHub account without access. | `gh auth status`, then `gh auth switch` to the right account. |
| Push to `dev`, `stage` or `main` is rejected | These branches are protected. | `git switch -c feature/name`, push that branch, open a PR. |
| `pre-push: push blocked` | A check failed on your computer. | Read the lines above the message, fix, commit, push again. |
| **Review required**, the Merge button is disabled | No approval yet. | Ask the reviewer. |
| **Source branch** check is red | The PR goes into the wrong branch. | Press **Edit** next to the PR title and change the base. |
| *This branch has conflicts* | The same lines changed on both sides. | See [Merge conflicts](#8-merge-conflicts). |

## 13. Cheat sheet

| Task | Command |
|---|---|
| Where am I, what changed | `git status` |
| Update `dev` | `git switch dev` then `git pull` |
| New branch | `git switch -c feature/name` |
| Commit | `git add <files>` then `git commit -m "Message"` |
| First push of a branch | `git push -u origin feature/name` |
| Open a PR | `gh pr create --base dev --reviewer molych` |
| Check status | `gh pr checks` |
| List open PRs | `gh pr list` |
