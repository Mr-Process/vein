# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-29

### Added

- `vein words [FILE...]` — count whitespace-separated words.
- `vein chars [FILE...]` — count Unicode scalar values.
- `count_words` and `count_chars` helpers with two new tests (seven tests total).
## [0.1.0] - 2026-12-29

### Added

- `vein` line counter for files and standard input.
- `vein json` pretty-printer over `std.json.format_pretty`.
- Five tests covering line counting, empty input, JSON output and malformed JSON.
- README with a captured screenshot, banner, mark and pass results.
- MIT license (NovaTerra Ventures LLC) and version metadata.
