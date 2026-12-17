# llm-evals

A smoke test that sends one prompt to Gemini and prints the reply with its latency.

## Prerequisites

- Git
- [uv](https://docs.astral.sh/uv/getting-started/installation/):
  - Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
  - macOS/Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`

  Open a new terminal after installing.
- Python 3.12 (uv downloads it if you don't have it)
- A [Gemini API key](https://aistudio.google.com/apikey)

## Setup

```sh
git clone https://github.com/ItzPranav61/llm-evals
cd llm-evals
uv sync
cp .env.example .env
```

1. In `.env`, replace `PASTE_KEY_HERE` with your API key.
2. List the models your key can use:

   ```sh
   uv run list_models.py
   ```

3. Put one of those names after `LLM_MODEL=` in `.env`.

## Run the smoke test

```sh
uv run hello_llm.py
```

A pass exits with code 0 and prints one line like this:

```text
provider=gemini model=<your-model> latency=<number>ms output='ok'
```

The wording of `output` can differ slightly between models.

## Troubleshooting

| Message | Fix |
| --- | --- |
| `Missing required environment variable: GEMINI_API_KEY` | Create `.env` and set your key. |
| `Missing required environment variable: LLM_MODEL` | Set `LLM_MODEL` to a name from `uv run list_models.py`. |

Variables already set in your shell take priority over `.env`. If the wrong key or model is used, unset them.
