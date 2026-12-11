# `ed code-review parent-board`

Show the open and landed task pull requests that target one GitHub parent
branch, with their review decisions, check results and merge status, and the
latest commit on the parent branch.

```sh
ed code-review parent-board example/app --parent feat/integration
ed code-review parent-board example/app --parent feat/integration --json
```

| Input | Meaning |
| --- | --- |
| `<owner/repository>` | Exact GitHub repository on github.com |
| `--parent <branch>` | Full branch name, such as `feat/integration`, without `origin/` or `refs/heads/` |
| `--json` | Emit the board as JSON on stdout |

The enabled Code Review extension runs the request; its page does not need to be
open. The GitHub CLI must be installed and signed in with access to the
repository. Check that account with `gh auth status`. The command uses this
Mac's account and does not accept `--machine`. It only reads GitHub: there are no
review, merge, branch, checkout, fetch or push operations.

The board loads the most recently updated pull requests first, 50 per page and
at most four pages. Closed pull requests that were not merged, and pull requests
to other branches, are left out. When more pull requests exist, the board says
it shows only the most recent ones. If the parent branch moves while the board
loads, the load fails and can be retried.

The text output lists each pull request with its state, review decision, merge
status, checks and the date it was last updated or landed, in your local date
format. JSON contains `selection` (`repository`, `branch`),
`latestIntegrationCommit` (`oid`, `messageHeadline`, `committedDate`), `pulls`,
`loadedAt` and `limited`. Dates use ISO 8601. Each pull request has its number,
title, head and base branch names, state, draft flag, review decision,
mergeability, merge state, `updatedAt`, `mergedAt`, merge commit and the latest
commit's check result. Missing review and check data stay null; missing checks
never mean success. `MERGED` shows as Landed. Merge status is what GitHub
reports, not permission to merge.

In Code Review, open the Parent PR board section. The repository and branch
start from the checkout under review: the repository from its GitHub `origin`
and the branch from its current branch. Change either field and choose Load
board. A failed refresh keeps the last board on screen with the error. Editing a
field clears the old board. Pull request and commit links open GitHub.

Invalid repositories or branch names exit 2. A missing parent branch exits 3.
A missing GitHub CLI or an unavailable engine exits 4. GitHub errors, such as an
inaccessible repository, exit 1 with GitHub's message.

[CodeReview commands](./README.md) · [CLI index](../README.md)
