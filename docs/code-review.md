# Code Review

Code Review reviews pull requests and follows live workspace changes from an Edith
panel tab. Turn it on in the Library, or run:

```sh
ed extensions enable codeReview
ed tools install quinjet
```

The extension needs the `quinjet` executable. When it is missing, the Code Review
page shows an Install Quinjet button and nothing else to do: Edith uses Homebrew
when it is present and otherwise downloads the verified release binary into
Edith's tools folder (see [Tools](./tools.md)). `ed tools install quinjet` runs
the same installer from a terminal.

The optional GitHub CLI adds the pull request widget. When it is missing, the
widget offers Install GitHub CLI; when it is signed out, it offers Sign in to
GitHub, which opens Settings > Tools and starts the browser sign in with a
one-time code. No terminal is involved in either case. Verify the installation:

```sh
ed tools ls --json | jq '.[] | select(.id == "quinjet")'
ed extensions info codeReview --json
```

Choose `embedded` to run workspaces inside Edith. Choose `cmux` to open them in
cmux, which must be installed separately in Applications. The default `app`
theme sends Edith's own light and dark palettes to Quinjet. Changing Edith's
theme or appearance updates every open Code Review session. Choosing a named Quinjet
theme keeps that explicit palette while still following light and dark appearance.
Named themes are discovered from the installed Quinjet version, so new Quinjet
palettes appear without an Edith update.
Both settings are available to scripts:

```sh
ed config set codeReviewTerminal embedded
ed config set codeReviewTheme app
ed config set codeReviewTheme tokyo-night
```

If Quinjet is missing, press Install Quinjet on the page, or retry
`ed tools install quinjet`. A remote machine without Quinjet needs its own copy;
the page names the usual way to get it for that platform. If cmux is unavailable, switch the terminal
back to `embedded`. Disable and re-enable the extension only to control its
visibility. It does not uninstall the command line tool or erase these settings.

## Review inbox, parent board and worktree status

The Code Review page has three sections: Reviews, Review inbox and Parent PR
board. Switching sections keeps every review terminal running.

- Review inbox lists pull requests waiting for your review or your team's
  review, assigned to you, or opened by you, from the GitHub CLI account and the
  repositories on the Home GitHub card. Opening one rechecks it and starts a
  review session focused on that pull request in the matching local checkout,
  or returns to the session already showing it.
- Parent PR board shows open and landed task pull requests for one parent
  branch. It starts from the repository and branch of the checkout under review.
- The worktree list shows whether each local worktree has uncommitted changes,
  reading one `git status` per worktree when the list opens, and offers Show in
  Finder.

The same features are available as `ed code-review inbox`, `ed code-review inbox-open`,
`ed code-review parent-board` and `ed code-review worktrees`; see the
[command reference](./cli/code-review/README.md). All of them only read GitHub and
your checkouts.
