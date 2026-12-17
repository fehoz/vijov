# vijov

vijov checks Markdown files for code watch problems and prints a short, stable report you can diff in CI.

vijov: compact md utility for code watch (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about code watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vijov/releases) and [wiki](https://github.com/fehoz/vijov/wiki)

## Why

Two details cause most bugs here. First, setext headings (underlined with === or ---) are easy to miss with a regex. Second, trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/vijov
```

No runtime dependencies. Tested with Node 20+.

## Usage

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

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- HTML blocks inside Markdown switch the parser into a different mode.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
vijov: file 1: ok - setext headings (underlined with === or ---) are easy to mis
vijov: file 2: warn - trailing double spaces create hard line breaks that editors 
vijov: file 3: ok - fenced code blocks can use backticks or tildes, and the fenc
vijov: file 4: ok - HTML blocks inside Markdown switch the parser into a differe
vijov: file 5: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
vijov: file 6: ok - heading anchors differ between renderers when titles contain
vijov: file 7: warn - setext headings (underlined with === or ---) are easy to mis
vijov: file 8: fix - trailing double spaces create hard line breaks that editors 
vijov: file 9: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
