# Architecture

`src/main.py` constructs `OnThisDayDocumentaryAgent` and logs the returned video
path.

## Layout

- `src/agents/documentary_agent.py`: orchestrates one run and video generation.
- `src/chains/documentary_chain.py`: LangChain `NewsScriptChain`.
- `src/tools/wikipedia.py`: Wikipedia "on this day" fetcher.
- `src/tools/video.py`: OpenAI Sora video generator.
- `src/tools/video_stitcher.py`: `moviepy` clip stitcher.
- `src/prompts/`: prompt templates for the script and the Sora video.
- `src/utils/settings.py`: settings loaded from the environment and `.env`.
- `tests/`: unit tests; external calls are mocked.
- `generation_prompt.txt`: prompt used to generate the initial version.

## Pipeline

1. `WikipediaOnThisDayTool.fetch` calls the Wikipedia REST endpoint
   `onthisday/events/<month>/<day>` with `requests` (10-second timeout) and
   returns events sorted by year with a `YYYY-M-D` date string.
2. `NewsScriptChain.run` sends the formatted events to `ChatOpenAI`
   (temperature `0.7`) using
   `src/prompts/documentary_anchor_script.txt`. The prompt asks for three
   chronologically ordered events, one paragraph each.
3. `OnThisDayDocumentaryAgent.generate_long_video` splits the script on blank
   lines. Fewer than three paragraphs logs an error and returns `None`.
   Otherwise it uses the first three paragraphs in order:
   - asks `Continue? (y/N)` before each clip;
   - calls Sora `create_and_poll` with model `sora-2` and `seconds="12"`;
   - downloads the clip to `<repo>/output/clip_<i>.mp4` and deletes the remote
     video;
   - stitches the clips to `<repo>/output/final_news_video.mp4` with `libx264`
     video, `aac` audio, and 24 frames per second.

The agent does not create the `output/` directory; create it before a run.

## Settings and tests

`src/utils/settings.py` uses `pydantic-settings` and validates `OPENAI_API_KEY`
at import time, so importing the chain or agent needs the key set.
`tests/conftest.py` seeds a dummy key, and the suite mocks Wikipedia, OpenAI,
and `moviepy`. `pyproject.toml` sets `pythonpath = ["src"]` because `src/` is
not an installable package. Continuous integration (CI) runs Ruff, Markdown
lint, and `pytest` on pull requests.
