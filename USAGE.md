# Using vijov

This usage guide shows how to run vijov on Markdown files, from a one-off code watch check to a step in a CI job.

```sh
npx vijov input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
