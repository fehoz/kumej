# Using kumej

This usage guide shows how to run kumej on Git repositories, from a one-off merge watch check to a step in a CI job.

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
