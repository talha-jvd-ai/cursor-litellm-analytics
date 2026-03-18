# Cursor Integration Guide

How the Cursor IDE connects to the LiteLLM proxy and what to know about supported modes, model names, and session management.

---

## How the Integration Works

Cursor normally sends chat requests directly to `https://api.openai.com`. By overriding the base URL in Cursor settings, all requests are redirected through the LiteLLM proxy instead:

```
Normal flow:  Cursor → api.openai.com
Our flow:     Cursor → ngrok → LiteLLM proxy → Anthropic/OpenAI
```

LiteLLM intercepts every request, logs the metrics (cost, tokens, latency, model), and forwards it to the real provider. Cursor receives the response as if it came directly from the provider it is completely transparent to the user.

> Reference: https://docs.litellm.ai/docs/tutorials/cursor_integration

---

## Supported Cursor Modes

| Mode | Supported | Notes |
|---|---|---|
| **Ask** | Yes | Full analytics tracking works |
| **Plan** | Yes | Full analytics tracking works |
| **Agent** | No | Uses Cursor's proprietary models, bypasses custom base URL |
| **Debug** | Yes | Works like Ask mode |

Agent mode uses Cursor's internal custom models and cannot be routed through a custom API key or base URL. This is a current Cursor limitation, not a LiteLLM issue.

> Source: https://docs.litellm.ai/docs/tutorials/cursor_integration — "Supported modes: Ask, Plan. Agent mode doesn't support custom API keys yet."

---

## Cursor Plan Requirement

**Cursor Pro plan is required** for named model selection (selecting specific models from the dropdown). On the Free plan, Cursor shows "Named models unavailable — Free plans can only use Auto."

Upgrade at: https://cursor.com/pricing

---

## Model Names in Cursor

Cursor validates model names against its own internal list before sending requests. This means you cannot use arbitrary names — you must use model identifiers that Cursor recognises.

The following model names are configured and validated to work:

| Model Name in Cursor | Provider | Description |
|---|---|---|
| `gpt-4.1` | OpenAI | GPT-4.1 — strong general coding model |

These names exactly match the `model_name` field in `litellm-config.yaml`. If you add a new model to the config, use a name from Cursor's recognised list.

---

## Reconfiguring Cursor Each Session

On the free ngrok plan, the HTTPS URL changes every time you restart ngrok. Each new session requires:

1. Start Docker Compose: `docker compose up`
2. Start ngrok: `ngrok http 4000`
3. Copy the new `https://` URL from ngrok output
4. In Cursor: **Settings → Models → Override OpenAI Base URL** → paste new URL with `/cursor`

```
Example: https://new-url.ngrok-free.app/cursor
```

---

## Step-by-Step Cursor Configuration Reference

For the initial setup or reconfiguration:

### 1. Open Cursor Settings

**Cursor Settings → Models**

### 2. Enter Virtual Key

- Scroll to **API Keys → OpenAI API Key**
- Paste your LiteLLM virtual key
- Toggle switch to **ON**

### 3. Set Base URL

- Find **Override OpenAI Base URL**
- Toggle to **ON**
- Enter: `https://your-ngrok-url.ngrok-free.app/cursor`

### 4. Add Models

Click **+ Add Custom Model** and add:
- `gpt-4.1`

Enable the toggle next to each.

### 5. Use in Cursor

- Open Ask mode with **Cmd+L**
- Select a model from the dropdown
- Send your message

---

## Verifying Requests Are Going Through LiteLLM

After sending a message in Cursor, check two places:

**ngrok terminal** — should show:
```
POST /cursor/chat/completions  200 OK
```

**LiteLLM Dashboard** (`http://localhost:4000/ui` → Usage tab) — should show the request with model name, tokens, and cost.

If ngrok shows `400 Bad Request`, see the troubleshooting section in `setup.md`.

---

## Known Limitations

- **Agent mode not supported** — Cursor's Agent mode bypasses custom API key routing entirely
- **ngrok URL changes on restart** — Free tier only; upgrade ngrok for a static domain
- **Cursor Pro required** — Free plan users cannot select named models
- **Tab completion not tracked** — Only chat completions (Ask/Plan) go through the proxy

---

## Reference Links

- LiteLLM Cursor Integration: https://docs.litellm.ai/docs/tutorials/cursor_integration
- Cursor Models Documentation: https://cursor.com/docs/models
- Cursor API Keys Guide: https://cursor.com/help/models-and-usage/api-keys
- ngrok Documentation: https://ngrok.com/docs
