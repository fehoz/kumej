# kumej

Need merge watch for Git repositories without pulling in a framework? kumej does that one job in plain Python.

kumej: compact git utility for merge watch (python)


## Links

- [Releases](https://github.com/fehoz/kumej/releases) and [wiki](https://github.com/fehoz/kumej/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/kumej
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kumej input.git
```

Or from code:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N refs |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, commit dates and author dates differ after a rebase. Second, merged branches are not always deleted on the remote.

## Edge cases it handles

- Default branch names vary between main, master and others.
- Shallow clones hide history that age checks depend on.
- Branch names can contain slashes, which look like paths.
- Tags can be lightweight or annotated, with different metadata.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Commit dates and author dates differ after a rebase. Merged branches are not always deleted on the remote. Default branch names vary between main, master and others. Shallow clones hide history that age checks depend on. Branch names can contain slashes, which look like paths. Tags can be lightweight or annotated, with different metadata.

## Example report

```
kumej: ref 1: warn - commit dates and author dates differ after a rebase
kumej: ref 2: fix - merged branches are not always deleted on the remote
kumej: ref 3: ok - default branch names vary between main, master and others
kumej: ref 4: warn - shallow clones hide history that age checks depend on
kumej: ref 5: fix - branch names can contain slashes, which look like paths
kumej: ref 6: fix - tags can be lightweight or annotated, with different metadat
kumej: ref 7: warn - commit dates and author dates differ after a rebase
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
