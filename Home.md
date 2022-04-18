# Remotes

You can get by `git remote -v`.

- `upstream`: https://github.com/konveyor/tackle-diva.
- `origin`: this repo.

# Branch structure

You can get by `git branch -vv`.

- `main`: The main branch of this repo. Upstream set to `origin/main`. Sometimes synced with `upstream` branch forcibly (for clear commits and PRs). Only stable versions (for me) should be pushed.
- `upstream` (not pushed to this repository): Upstream set to `upstream/main`, convenient for performing rebase and merge.
- `dev`, `issue-<number>` or others: Working branch. Dirty commits are allowed.

# Pull/push operation

Just for reference. Do carefully at your own risk.

## Pull (force sync with `upstream`)

If your working `main` branch is safe to be deleted, at main branch,

```
git fetch upstream && git reset --hard upstream/main
```

Alternatively you can merge `upstream` to `main` (it's typical way), but `main` would be more clumsy.

## Push (creating PR)

**This is a method to create the commit you want without manual operations (in rebase).
If you do not mind manual operations there is more simple method.**

Creates a rebased and preferably squashed commit to `upstream/main`.
Suppose that the code, based on which you want to create a PR, is on `main` branch

First you create rebased commit to `upstream/main`
(where `for-rebase` can be any branch name):

```
git checkout main
git co -b for-rebase
git rebase upstream/main
git commit -m "..."
```

Then  you create squashed commit
(where `issue-11` can be any branch name, but note that its name is shown in the PR):

```
git checkout upstream/main
git checkout -b issue-11
git merge --squashed for-rebase
git c -m"<commit message shown in commit and PR in original repo>"
git push
```

Then create a PR based on the `issue-11` on this repo's webpage.





