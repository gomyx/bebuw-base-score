# bebuw-base-score

Small Python command for base score across URLs, written so the output can be committed and diffed.

bebuw-base-score - base score for URLs, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about base score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/bebuw-base-score/releases) and [wiki](https://github.com/gomyx/bebuw-base-score/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m bebuw-base-score sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/bebuw-base-score
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
bebuw-base-score [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
bebuw-base-score [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bebuw-base-score [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
bebuw-base-score [repair] URL #4: query parameter order is not significant to most servers but
bebuw-base-score [note] URL #5: internationalized domain names are compared in punycode form
bebuw-base-score [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
bebuw-base-score [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
bebuw-base-score [pass] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bebuw-base-score [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
