# Google-hosted LLMs and Ollama

Small scripts for trying the same kind of work on a Google-hosted model (Gemini) and on a local one with Ollama, so I can compare them or switch between them.

| Script | What it does |
|---|---|
| `google/hosted_llm.py` | Asks Gemini for a Dockerfile for the language you type in |
| `ollama/generate_dockerfile.py` | Does the same with a local `llama3.2` |
| `google/ha_agent.py` | Answers questions about my home with Gemini and the Home Assistant MCP server. Read-only unless you set `ALLOW_CONTROL=1` |
| `google/ha_list_tools.py` | Lists the tools the Home Assistant MCP server offers, without calling a model |
| `google/ha_daily_briefing.yaml` | A Home Assistant automation that writes a home and electricity briefing every evening |

## Which one to use

I'd start with a Google-hosted model for a quick test. You need an API key but no GPU, Google runs the infrastructure, and you get access to large models.

Ollama suits local development and anything private. It works offline, your data stays on your machine, and you control the model files and the runtime.

Keep prompts and code flexible enough to switch providers. To choose between them, run the same prompt on both and compare quality, speed and cost. Privacy, model availability and budget matter too.

## Commands

### Ollama

Install Ollama, then pull a model such as `llama3.1`, `mistral` or `qwen2.5`. The Dockerfile script uses `llama3.2`, so pull that one to run it.

```bash
ollama pull llama3.1
ollama run llama3.1
```

### Google AI

```bash
export GOOGLE_API_KEY="your_api_key_here"
```

Then call the model you want through the Google SDK or the REST API. Keep API keys in environment variables or a secret manager.
