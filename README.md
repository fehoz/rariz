# rariz

Need level count for log files without pulling in a framework? rariz does that one job in plain Python.

rariz: compact log utility for level count (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about level count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/rariz/releases) and [wiki](https://github.com/fehoz/rariz/wiki)

## Why

Two details cause most bugs here. First, timestamps come in several formats in the same file once services are mixed. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/rariz
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m rariz input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Time zones are often implied rather than written.
- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools.

## Example report

```
rariz: line 1: warn - timestamps come in several formats in the same file once ser
rariz: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
rariz: line 3: ok - time zones are often implied rather than written
rariz: line 4: fix - log rotation can split one event across two files
rariz: line 5: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
