# desob

This repository holds desob, a dependency-free Python helper that makes dedup diff on log files predictable.

desob: compact log utility for dedup diff (python)


## Links

- [Releases](https://github.com/tahuq/lesab/releases) and [wiki](https://github.com/tahuq/lesab/wiki)

## Why

The tool exists because multi-line stack traces break line-oriented tools. A related trap is that log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/tahuq/lesab
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m desob input.log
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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
desob: line 1: warn - multi-line stack traces break line-oriented tools
desob: line 2: warn - log rotation can split one event across two files
desob: line 3: fix - time zones are often implied rather than written
desob: line 4: fix - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

desob only handles dedup diff for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
