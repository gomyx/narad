# narad

Small TypeScript command for dst gap across dates and durations, written so the output can be committed and diffed.

narad - dst gap for dates and durations, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/narad/releases)
- [Wiki](https://github.com/gomyx/narad/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:gomyx/narad
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx narad sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
narad [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
narad [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
narad [note] timestamp #3: the IANA time zone database changes several times a year
narad [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
narad [repair] timestamp #5: adding a month to January 31 has no single right answer
narad [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
narad [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
narad [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
