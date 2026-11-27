# `ed voice vocab`

[`ed voice`](./README.md)

[The `ed` command line](../README.md)

```bash
ed voice vocab [ls] [--json]
ed voice vocab add WORD [--json]
ed voice vocab rm WORD [--json]
```

The custom vocabulary holds names and terms the recognizer should expect, such as project names and jargon. They are passed to the recognizer as hints and their spelling is kept in the inserted text. `ls` lists them, and a bare `ed voice vocab` does the same. `add` takes one word or a quoted phrase of up to 80 bytes without commas; adding a word that is already listed changes nothing, and the list holds at most 200. `rm` removes a word regardless of case and exits with a not found error when it is not listed. JSON output has `words`, and `add` and `rm` also report `action` and `changed`.
