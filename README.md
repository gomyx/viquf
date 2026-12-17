# viquf

viquf is a Python utility that inspects URLs for relative report issues and returns a precise exit code.

viquf - relative report for URLs, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about relative report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/viquf/releases) and [wiki](https://github.com/gomyx/viquf/wiki)

## Running it

```sh
python -m viquf sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/viquf
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
viquf [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
viquf [repair] URL #2: internationalized domain names are compared in punycode form
viquf [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
viquf [pass] URL #4: query parameter order is not significant to most servers but
viquf [note] URL #5: default ports (80, 443) are usually dropped in canonical for
viquf [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
viquf [note] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
viquf [note] URL #8: internationalized domain names are compared in punycode form
viquf [pass] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
