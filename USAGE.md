# Using joguj

This usage guide shows how to run joguj on environment files, from a one-off path diff check to a step in a CI job.

```sh
npx joguj input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
