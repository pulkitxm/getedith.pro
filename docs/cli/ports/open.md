# `ed ports open`

[`ed ports`](./README.md)

[The `ed` command line](../README.md)

```bash
ed ports open PORT [--json]
```

Opens `http://localhost:PORT` in the default browser, or `https` when the server was started with HTTPS. Databases such as PostgreSQL, MySQL, Redis and MongoDB serve no web pages, so the command fails and suggests copying the address instead. JSON output reports `opened` and `url`.
