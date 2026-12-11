# `ed studio fonts`

[Back to `ed studio`](./README.md)

Lists the installed font faces you can put on a font proof sheet, without
changing any font.

```sh
ed studio fonts
ed studio fonts --query "helvetica bold"
ed studio fonts --json
```

| Flag | What it does |
| --- | --- |
| `--query <words>` | Keeps faces whose family, style or PostScript name contain every word, ignoring case. |
| `--refresh` | Reads the installed fonts again. The list is otherwise cached for five minutes. |
| `--json` | Emits an array of `postScriptName`, `family`, `style` and `source` objects. |

Plain output prints the PostScript name, family and style, separated by tabs.
Pass exact PostScript names to the proof sheet tool:

```sh
ed studio run font.proof-sheet --set faces=Helvetica,Helvetica-Bold --set "sample=Hello नमस्ते" --set sizes=18,36
ed studio run font.proof-sheet Regular.ttf Bold.ttf --output-dir ~/Desktop/proofs
```

See [`ed studio run`](./run.md) for the proof sheet settings. The PDF names each
face's family, style, PostScript name and source, shows the sample at every
size, and highlights and lists by code point every character the face lacks,
even where a fallback font draws it.

In Studio, open **Font proof sheet** from **Tools** or drop font files on it.
Search installed faces by family, style or PostScript name and add or remove
them, edit the sample and sizes, and watch the preview update. **Export PDF**
saves the proof where Studio saves results. Font files are read in place and are
never installed or changed.

The invoke action `studio.fonts.open` takes `{"paths": ["/absolute/Regular.ttf"]}`
with 1 to 12 font files, checks that they open, and brings up the proof sheet in
Studio with those files. It returns `{"opened": true}`.

[All `ed` commands](../README.md)
