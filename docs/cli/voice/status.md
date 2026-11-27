# `ed voice status`

[`ed voice`](./README.md)

[The `ed` command line](../README.md)

```bash
ed voice status [--json]
```

Reports how dictation is set up and changes nothing. A bare `ed voice` does the same. JSON output has `enabled`, `phase` (`idle`, `starting`, `listening`, `finishing` or `inserting`), `holdKey`, `holdKeyName`, `holdKeyListening`, `mode` (`hold` or `toggle`), `shortcut`, `insertion` (`paste` or `type`), `locale`, `localeName`, `engine` (`speechAnalyzer` or `speechRecognizer`), `vocabulary`, `rawApps`, `skippedApps`, `removeFillers`, `spokenCommands`, `keepHistory`, `historyCount`, `wordsToday`, `last` (the last dictation, or null), `backgroundTesting` and `permissions` with `microphone` and `speechRecognition` (`granted`, `denied` or `notDetermined`) and `accessibility` (true or false).
