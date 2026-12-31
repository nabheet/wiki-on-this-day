# On This Day Agentic Documentary Video Generator

Agentic LangChain system that turns Wikipedia history into a news video.

## Prerequisites

- Python 3.10 or newer.
- [uv](https://docs.astral.sh/uv/).
- An OpenAI API key for the APIs the code calls: OpenAI chat completions and
  the OpenAI video API (Sora, model `sora-2`).

## Install and configure

```sh
uv sync
export OPENAI_API_KEY=sk-your-key
```

`src/utils/settings.py` reads `OPENAI_API_KEY` from the environment or from a
`.env` file in the repository root. The key is required at import time.

## Run

```sh
mkdir -p output
uv run python src/main.py
```

The run fetches today's events from the Wikipedia API, asks an OpenAI model for a
documentary script, and prompts `Continue? (y/N)` before each Sora clip. On
success it logs `Video generated: ...` and writes
`output/final_news_video.mp4`. The script needs at least three paragraphs
(blank-line separated); if the model returns fewer, no video is written.

## Capabilities

- Fetches and date-tags "on this day" events from the Wikipedia REST API using
  `requests`.
- Uses LangChain (`ChatOpenAI`) with the prompt in
  `src/prompts/documentary_anchor_script.txt` to select three events and write a
  narration script.
- Generates up to three 12-second videos with OpenAI Sora (`sora-2`), downloads
  them to `output/clip_0.mp4` through `output/clip_2.mp4`, deletes each remote
  video after download, and stitches them into the final video with `moviepy`.
- Side effects: calls Wikipedia and OpenAI, writes files under `output/`, and
  deletes the Sora videos it created.

Layout, pipeline details, and prompt roles are in
[docs/architecture.md](docs/architecture.md).

## Development

```sh
uv sync --group dev
uv run --group dev pytest
uv run ruff check .
uv run ruff format --check .
npx -y markdownlint-cli2
```

The tests mock Wikipedia, OpenAI, and `moviepy`, so the suite needs no network
access, API key, or `ffmpeg`. Continuous integration (CI) runs lint, Markdown
lint, and the test suite on every pull request.

## License

Released under the MIT license; see [LICENSE](LICENSE).
