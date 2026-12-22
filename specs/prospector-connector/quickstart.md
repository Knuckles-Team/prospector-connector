# CONN-PROSPECTOR-CONNECTOR — Quickstart

## Scenario

The owner of a small business looks for shops in a town that have no website.

## Commands

```sh
uv sync --all-extras
uv run pytest tests
uv run scion-connector check
```

The tests use recorded answers. With the settings of [plan.md](plan.md#settings) the status tool names each configured system.
