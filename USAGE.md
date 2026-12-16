# Using vihec

This usage guide shows how to run vihec on calendar files, from a one-off all day check to a step in a CI job.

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
