# wozen

wozen is a TypeScript utility that inspects version strings for version sort issues and returns a precise exit code.

wozen - version sort for version strings, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about version sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/wozen/releases) and [wiki](https://github.com/gomyx/wozen/wiki)

## Running it

```sh
npx wozen sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/wozen
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
wozen [note] version #1: numeric pre-release identifiers compare numerically, others 
wozen [note] version #2: pre-release versions sort before the release with the same c
wozen [note] version #3: build metadata after + is ignored for precedence
wozen [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
wozen [repair] version #5: leading zeros in numeric fields are invalid
wozen [note] version #6: a leading v is common in tags but not part of the semver gra
wozen [pass] version #7: numeric pre-release identifiers compare numerically, others 
wozen [pass] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
