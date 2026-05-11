# llmspeed

This is the GitHub home of **[llm-speed.com](https://llm-speed.com)** — a
crowdsourced LLM inference-speed leaderboard with reproducible, signed
benchmark runs.

## Where to find things

| What | Where |
|---|---|
| Project website | https://llm-speed.com |
| CLI source (Python) | https://github.com/meadow-kun/llm-speed |
| Orchestrator + web | https://github.com/meadow-kun/llm-speed-web |
| GitHub Action | https://github.com/meadow-kun/llm-speed-action |
| Methodology | https://llm-speed.com/methodology |
| Privacy policy | https://llm-speed.com/privacy |

## Install

```sh
pipx install llm-speed
llm-speed bench
```

Or on Apple Silicon:

```sh
uv tool install --python 3.12 --with mlx-lm llm-speed
llm-speed bench
```

License: Apache-2.0.
