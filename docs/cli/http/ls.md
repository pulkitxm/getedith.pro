# `ed http ls`

[`ed http`](./README.md)

[The `ed` command line](../README.md)

```bash
ed http ls [--json]
```

Lists every saved request as `<collection>/<request>` with its method and URL, then the environments with the active one marked. `ed http list` is an alias, and `ed http` alone runs it. JSON output has `collections`, each with `id`, `name`, `keepCookies` and `requests` (`id`, `name`, `path`, `method`, `url`, `body`, `auth`, `tests`), and `environments`, each with `name`, `active`, `variables` and `secrets`. Only variable names are listed, never values.
