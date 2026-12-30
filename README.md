<div align="center">

<img src="docs/banner.svg" alt="vein — Count the lines. Tidy the JSON." width="100%">

[![version](https://img.shields.io/badge/version-0.2.0-e11d48?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-e11d48?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-e11d48?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-f43f5e?style=flat-square)](https://novaterraventures.digital/vein/)

**Count the lines. Tidy the JSON.**


Site: https://novaterraventures.digital/vein/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

A single-binary command-line tool written in [Blood](https://github.com/anomalyco/blood). `vein` counts lines the way `wc -l` does and pretty-prints JSON with two-space indentation. It uses only the Blood standard library — no dependencies beyond Blood itself.

![vein running in a terminal](docs/screenshot.png)

## What it does

- `vein FILE...` — print `N name` for each file, and a total when given two or more.
- `vein` with no arguments — count lines read from standard input.
- `vein json [FILE]` — read JSON from a file or standard input and print it indented by two spaces.
- `vein words [FILE...]` — count whitespace-separated words.
- `vein chars [FILE...]` — count Unicode scalar values.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build          # produces ./blood_apps
```

## Usage

```sh
$ ./blood_apps main.blood package.blood
71 main.blood
5 package.blood
76 total

$ printf 'a\nb\n' | ./blood_apps
2

$ printf 'hello world\nfoo bar baz\n' | ./blood_apps words
5

$ printf 'hello world\nfoo bar baz\n' | ./blood_apps chars
24

$ printf '{"name":"vein","tags":["blood","cli"]}' | ./blood_apps json
{
  "name": "vein",
  "tags": [
    "blood",
    "cli"
  ]
}
```

Malformed JSON prints `invalid JSON` to standard error and exits 0 without writing to standard output.

## Tests

Run on 2026-12-29 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=7 executed=0 passed=7 failed=0 skipped=0 refused=0 cached=7

$ blood build
ok: built blood_apps.main -> blood_apps
```

## How it works

- `count_lines(text)` — `text.lines().len()`, so a trailing newline does not add an empty line.
- `format_json(text)` — wraps `std.json.format_pretty` and returns `std.json.Bad` on malformed input.
- `main` — reads arguments through `std.os.args()` and provides the `std.sys.Host` service.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | The CLI and its five tests |
| `package.blood` | Blood package manifest |
| `docs/screenshot.png` | Captured terminal output |
| `docs/banner.svg`, `docs/logo.svg` | Project mark and banner |
| `VERSION`, `CHANGELOG.md`, `LICENSE` | Version, history and MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/vein/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.2.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```

