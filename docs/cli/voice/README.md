# `ed voice`

`ed voice` is the command-line surface for the Voice Type page under Mac Utilities. Voice Type is push to talk dictation: hold a key, speak, and the text is put at the cursor of the app in front. Speech is recognized on this Mac and never sent anywhere. The commands report how dictation is set up, list recent dictations, edit the custom vocabulary, pick the language and transcribe an audio file.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed voice status`](./status.md) | Reports the hold key, mode, language, engine, today's word count and permissions. |
| [`ed voice history`](./history.md) | Lists the dictations kept on this Mac, newest first. |
| [`ed voice vocab`](./vocab.md) | Lists, adds and removes custom vocabulary words. |
| [`ed voice language`](./language.md) | Lists on-device languages, or picks the one to recognize. |
| [`ed voice file`](./file.md) | Recognizes the speech in an audio file with the same recognizer and cleanup. |

## How dictation works

Hold Right Option (or the key chosen in settings) to record and let go to insert. In Tap to toggle mode one tap starts and the next inserts. The shortcut under Shortcuts, Control Option D by default, works the same way: held it is push to talk, pressed briefly it toggles. A pill shows the input level and the words so far, and Escape cancels without typing anything.

Recognition uses the on-device speech models of macOS 26 and later, and the older on-device recognizer on earlier systems. Voice Type refuses to dictate in a language that cannot be recognized on this Mac instead of falling back to a server.

After recognition the text is cleaned up: filler words are dropped, spoken commands (new line, new paragraph, comma, period, question mark, exclamation mark, colon) become punctuation, and sentences are capitalized. Apps listed under Raw text, terminals and code editors by default, get the words as spoken with no capitals or sentence punctuation added.

## Why text is pasted

By default the text is pasted: Voice Type saves everything on the clipboard, puts the dictation there marked as transient so clipboard managers skip it, presses Command V, and puts the saved contents back a moment later. Pasting inserts a long dictation in one step, works in every text field including terminals and web pages, and keeps the whole dictation as a single undo. If something else is copied during that moment, Voice Type leaves the clipboard alone rather than overwriting it. The Typing option sends the characters as key events instead and never touches the clipboard; it is slower for long text and some apps drop characters. Both need Accessibility. Nothing is typed while a password field has secure input, and the text is kept as the last dictation so it can be copied.

## Privacy

Audio is used only while the key is held and is never written to disk. History is off by default; when on, it keeps the last 50 dictations in Edith's data folder on this Mac, and turning it off deletes them. Nothing runs while idle: the microphone, recognizer and pill exist only during a dictation.
