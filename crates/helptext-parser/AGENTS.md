# helptext-parser

## Known gotchas

- Cobra parser: blank lines in Flags/GlobalFlags sections transition to `Section::Done` — without this, trailer text (e.g. `Use "tool [command] --help"`) gets misparsed as flags
- Cobra parser: positional args are extracted from the usage line (`<required>`, `[optional]`), not from flag definitions — reserved tokens (`flags`, `command`) are filtered out
