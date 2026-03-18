# Cursor LiteLLM Analytics

A lightweight analytics layer that tracks model usage, cost, latency, and token consumption when using different AI models in Cursor IDE chat sessions.

## What This Does

Routes Cursor IDE chat requests through a LiteLLM proxy server, enabling real-time analytics on:

- **Cost** — USD cost per request, per model
- **Token Usage** — Prompt and completion token counts
- **Latency** — Response time per model
- **Model Comparison** — Side-by-side evaluation of Anthropic and OpenAI models

## Architecture

```
Cursor Chat (Ask/Plan mode)
        │
        ▼
  ngrok HTTPS tunnel
        │
        ▼
  LiteLLM Proxy (localhost:4000)  ←── PostgreSQL (analytics storage)
        │
        ▼
  Anthropic / OpenAI API
```

## Supported Models - You can add any model to start with

| Model | Provider |
|---|---|
| `gpt-4.1` | OpenAI |

## Quick Start

### Prerequisites

- Docker Desktop
- Cursor Pro plan
- OpenAI API keys
- Free [ngrok](https://ngrok.com) account (HTTPS tunnel)

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/talha-jvd-ai/cursor-litellm-analytics.git
cd cursor-litellm-analytics

# 2. Configure environment
cp .env.example .env
# Edit .env with your API keys, DATABASE_URL, and LiteLLM keys

# 3. Start services
docker compose up

# 4. Start ngrok tunnel (new terminal)
ngrok http 4000
```

Then configure Cursor to point to the ngrok URL. See the full [Setup Guide](docs/setup.md).

## Documentation

| Doc | Description |
|---|---|
| [Setup Guide](docs/setup.md) | Complete installation and configuration steps |
| [Cursor Integration](docs/cursor-integration.md) | How Cursor connects to LiteLLM, supported modes, model names |
| [Dashboard Guide](docs/dashboard.md) | How to use the LiteLLM dashboard to analyze metrics |
| [Future Enhancements](docs/cursor-command.md) | Planned improvements beyond MVP |

## Known Limitations

- **Agent mode not supported** — Cursor's Agent mode bypasses custom API key routing
- **Cursor Pro required** — Free plan cannot select named models
- **ngrok URL changes on restart** — Free tier only; update Cursor base URL each session

## References

- [LiteLLM Documentation](https://docs.litellm.ai)
- [LiteLLM Cursor Integration](https://docs.litellm.ai/docs/tutorials/cursor_integration)
- [Cursor API Keys](https://cursor.com/help/models-and-usage/api-keys)
