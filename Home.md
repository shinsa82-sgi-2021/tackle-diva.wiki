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

## Push (creating PR)

Creates a rebase commit to `upstream/main`:

```
git rebase upstream/main
git commit -m "..."
git push
```

Then create a PR on this repo's webpage.





