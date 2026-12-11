# Schema check

[The `ed` command line](../README.md)

`ed schema-check validate SCHEMA DOCUMENT...` validates local JSON documents
against a local JSON Schema. Relative paths resolve against the current
directory. The Schema check page offers the same validation through file
pickers.

| Command | Purpose |
| --- | --- |
| [validate](./validate.md) | Report every problem with its property path as Markdown or JSON. |

Schemas and the documents they check are read from local files only; remote
`$ref` URLs are not fetched.
