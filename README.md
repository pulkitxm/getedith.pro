# Edith

Edith is a macOS app built from extensions: coding agents, terminals, remote
machines, music, clipboard, downloads and more, in one window. It needs macOS 14
or later on Apple silicon.

The source code is private. This repository is Edith's community home: tell us
what is broken or what you want next, and read the public docs and agent skills.

## Get Edith

Edith is at [getedith.pro](https://getedith.pro). It updates itself, and
extensions install and update from the Extensions page in the app.

On an older install that no longer updates, run:

```sh
curl -fsSL https://getedith.pro/update_app_to_latest.sh | bash
```

## Report a bug

[Open a bug report](https://github.com/pulkitxm/getedith.pro/issues/new?template=bug_report.yml).
Include your Edith version (Edith menu, About Edith, or `ed version`), your
macOS version and the steps that make it happen. Search the
[open issues](https://github.com/pulkitxm/getedith.pro/issues) first and add
to an existing one when it is the same problem.

## Request a feature

[Open a feature request](https://github.com/pulkitxm/getedith.pro/issues/new?template=feature_request.yml)
for a new extension, a change to an existing one, or anything in the app.
Describe the problem you want solved before the solution you have in mind.

## Ask a question

Use [Discussions](https://github.com/pulkitxm/getedith.pro/discussions) for
questions, setups and ideas that are not ready to be a request.

## Security

Do not open a public issue for a vulnerability. Report it privately as described
in [SECURITY.md](SECURITY.md).

## Pull requests

The files here are copied from Edith's private source, so code changes cannot
be merged here. Describe the fix in an issue instead and it will be made in the
source.

## What is here

| Path | Holds |
| --- | --- |
| `docs/` | Public documentation for Edith's tools and the `ed` command line |
| `skills/` | Agent skills that work with Edith |
| `update.sh` | The updater for installs that no longer update themselves |

Made by Pulkit.
