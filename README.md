# harbor-langsmith

LangSmith plugin for [Harbor](https://github.com/harbor-framework/harbor) jobs. It records each Harbor job to LangSmith as an experiment, and with `--record` attaches the files the agent changed to each trial run.

```bash
pip install "harbor[langsmith]"
export LANGSMITH_API_KEY=...
harbor run ... --plugin langsmith
```

You can also pass the full import path:

```bash
harbor run ... --plugin harbor_langsmith:LangSmithPlugin
```

Optional environment variables:

- `HARBOR_LANGSMITH_DATASET`
- `HARBOR_LANGSMITH_EXPERIMENT` — create or reuse a named shared experiment session; the name is used verbatim, linked to the synced dataset at creation, and is not closed by individual Harbor jobs
- `HARBOR_LANGSMITH_EXPERIMENT_ID` — reuse an existing experiment session instead of creating a Harbor-job-specific session
- `LANGSMITH_ENDPOINT`
- `LANGSMITH_WORKSPACE_ID`
- `HARBOR_LANGSMITH_SYNC_DATASET=false`
- `HARBOR_LANGSMITH_FAIL_FAST=true`

Plugin kwargs (CLI `--pk` or job config `kwargs:`) mirror the constructor options:
`dataset_name`, `experiment_name`, `experiment_id`, `endpoint`, `api_key`,
`workspace_id`, `sync_dataset`, and `fail_fast`.

## Development

```bash
uv sync
uv run pytest
uv run ruff check . && uv run ruff format --check . && uv run ty check src
```

To release, bump `version` in `pyproject.toml`, merge, then publish a GitHub release tagged `v<version>`. The release workflow publishes to PyPI through trusted publishing.
