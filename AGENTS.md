# AGENTS.md

Fetches "on this day" historical events from Wikipedia, has a language model
rewrite them as a documentary script, generates presenter clips with OpenAI
Sora, and stitches one daily video. Global OpenCode rules apply in addition to
this file.

## Layout

- `src/main.py`: entry point.
- `src/agents/`, `src/chains/`: orchestration and script chain.
- `src/tools/`: Wikipedia fetcher, Sora video tool, clip stitcher.
- `src/prompts/`, `src/utils/`: prompt files and settings.
- `tests/`: unit tests; external calls are mocked.
- `generation_prompt.txt`: prompt used to generate the initial version.

## Commands

Python 3.10 or newer. Continuous integration (CI) runs:

```bash
uv sync --frozen --group dev
uv run ruff check .
uv run ruff format --check .
npx -y markdownlint-cli2
uv run pytest
```

Run with `uv sync` then `uv run python src/main.py`; running needs
`OPENAI_API_KEY`, and tests use a dummy value only to satisfy import-time
settings validation. Locally, after `uv sync --group dev`, run
`uv run --group dev pytest`.

## Traps

- `src/` is not an installable package; pytest finds it through `pythonpath`
  in pyproject and ruff treats the top-level modules as first-party.
- Settings validate `OPENAI_API_KEY` at import, so any import needs it set.
- The suite mocks Wikipedia, OpenAI, and moviepy; keep it network-free and
  ffmpeg-free.
- Uses modern LangChain; do not introduce `langchain_classic`.
- Wikipedia access uses `requests` only.
