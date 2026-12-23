# debij

With a default limit of 2216 findings, debij is a command-line program that checks its input and prints one line per problem.

Each rule marks large inputs for every input, and a config entry limits repeated keys when asked. Every warning sorts wide columns in a stable order, and a baseline counts broken links without a network.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about etag weak scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/debij/releases) and [wiki](https://github.com/fehoz/debij/wiki)

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, Vary: Origin is needed when the allowed origin depends on the request.

## Usage

```sh
python -m debij input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/fehoz/debij
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
debij: request 1: warn - a 304 response carries no body, so validators matter
debij: request 2: fix - Vary: Origin is needed when the allowed origin depends on th
debij: request 3: warn - redirects drop or keep the method depending on the status co
debij: request 4: warn - header names are case-insensitive but some proxies still man
debij: request 5: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
debij: request 6: warn - a CORS preflight is only sent for non-simple methods or head
debij: request 7: ok - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
