# harbor-queue

`harbor-queue` is a lightweight job queue used by the platform team for background work.
It ships an in-memory backend by default and supports pluggable storage adapters.

## Development

```
pip install -e .[dev]
pytest
```

The package version is recorded in the `VERSION` file at the repository root; packaging
metadata in `pyproject.toml` is generated from that value during the release process.
