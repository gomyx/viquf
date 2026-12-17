# Using viquf

This usage guide shows how to run viquf on URLs, from a one-off relative report check to a step in a CI job.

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

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
