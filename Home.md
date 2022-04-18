# Remotes

You can get by `git remote -v`.

- `upstream`: https://github.com/konveyor/tackle-diva.
- `origin`: this repo.

# Branch structure

You can get by `git branch -vv`.

- `main`: The main branch of this repo. Upstream set to `origin/main`. Sometimes synced with `upstream` branch forcibly (for clear commits and PRs). Only stable versions (for me) should be pushed.
- `upstream` (not pushed to this repository): Upstream set to `upstream/main`, convenient for performing rebase and merge.
- `dev`, `issue-<number>` or others: Working branch. Dirty commits are allowed.

