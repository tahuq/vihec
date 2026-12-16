# vihec

Use vihec when you want all day on calendar files to fail loudly in CI instead of quietly in production.

All day checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about all day
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/vihec/releases) and [wiki](https://github.com/tahuq/vihec/wiki)

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/vihec
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx vihec sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N events |
| `--json` | emit a JSON array of findings |

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

All-day events use DATE values, not midnight date-times. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events.

## Example run

```
[FIXABLE] vihec event=1 all-day events use DATE values, not midnight date-times
[WARN] vihec event=2 recurrence rules with time zones expand differently across D
[OK] vihec event=3 VTIMEZONE blocks can disagree with the current IANA rules
[OK] vihec event=4 lines longer than 75 octets must be folded
[OK] vihec event=5 exceptions to a recurrence are stored as separate RECURRENCE
[OK] vihec event=6 UID collisions make clients merge unrelated events
[FIXABLE] vihec event=7 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
