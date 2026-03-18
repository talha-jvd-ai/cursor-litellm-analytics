# Setup Guide

Complete step-by-step guide to setting up the Cursor LiteLLM Analytics Proxy from scratch.

---

## Project Overview

This project routes Cursor IDE chat requests through a LiteLLM proxy server, enabling analytics tracking of model usage, cost, latency, and token consumption across multiple LLM providers (Anthropic, OpenAI).

```
Cursor Chat (Ask/Plan mode)
        │
        ▼
  ngrok HTTPS tunnel
        │
        ▼
  LiteLLM Proxy (localhost:4000)
  ├── Logs: cost, tokens, latency, model
  └── Forwards to provider
        │
        ▼
  Anthropic / OpenAI API
        │
        ▼
  Response back to Cursor
```

> **Note:** Only Ask and Plan modes are supported. Agent mode in Cursor does not support custom API key routing. Cursor Pro plan is required for named model selection.

---

## Prerequisites

Before starting, make sure you have the following:

| Requirement | Details |
|---|---|
| **Docker Desktop** | Download from https://www.docker.com/products/docker-desktop |
| **Cursor Pro** | Required for named model selection. https://cursor.com/pricing |
| **OpenAI API Key** | https://platform.openai.com/api-keys |
| **ngrok Account** | Free HTTPS tunnel. https://ngrok.com |

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/talha-jvd-ai/cursor-litellm-analytics.git
cd cursor-litellm-analytics
```

---

## Step 2 — Create Your `.env` File

Copy the example file and fill in your credentials:

```bash
cp .env.example .env
```

Open `.env` and fill in each value:

```bash
# LLM Provider API Keys
OPENAI_API_KEY=sk-your-key-here

# LiteLLM Keys
LITELLM_MASTER_KEY=sk-cursor-analytics-2026
LITELLM_SALT_KEY=sk-your-unique-salt-here

```

> **Important:** `LITELLM_SALT_KEY` is used to encrypt stored API keys. **Never change it after the first run** or you will lose access to stored credentials. 

---

## Step 3 — Review `litellm-config.yaml`

The config file defines which models are available through the proxy. The current configuration includes:

```yaml
model_list:

  - model_name: gpt-4.1
    litellm_params:
      model: openai/gpt-4.1
      api_key: os.environ/OPENAI_API_KEY
      drop_params: true
      additional_drop_params: ["stream_options"]

litellm_settings:
  drop_params: true

general_settings:
  master_key: sk-cursor-analytics-2026
```

> **Note on `additional_drop_params`:** Cursor sends a `stream_options.include_usage` parameter that some models do not support. This setting explicitly drops it to prevent 400 errors.

---

## Step 4 — Start LiteLLM via Docker Compose

Make sure Docker Desktop is running, then:

```bash
docker compose up
```

First run will take 2–3 minutes to pull images. Wait until you see:

```
litellm-proxy  | Application startup complete
```

**Verify the dashboard is accessible:**

Open your browser and go to: `http://localhost:4000/ui`

Login with:
- **Username:** `admin`
- **Password:** Value of `LITELLM_MASTER_KEY` from your `.env` (e.g. `sk-cursor-analytics-2026`)

You should see the LiteLLM Admin Dashboard.

---

## Step 5 — Set Up ngrok

Cursor requires a publicly accessible **HTTPS** URL for the custom base URL. ngrok provides this tunnel from the internet to your local port 4000.

### Install ngrok

**Mac:**
```bash
brew install ngrok
```

**Or download directly** from https://ngrok.com/download

### Authenticate ngrok

1. Sign up at https://ngrok.com (free account)
2. Go to https://dashboard.ngrok.com/get-started/your-authtoken
3. Copy your auth token and run:

```bash
ngrok config add-authtoken YOUR_TOKEN_HERE
```

### Start the Tunnel

Open a new terminal (keep Docker Compose running in the original terminal) and run:

```bash
ngrok http 4000
```

You will see output like:

```
Forwarding    https://abc123.ngrok-free.app -> http://localhost:4000
```

**Copy the `https://` URL** — you will need it in the next step. Keep this terminal open for the entire session.

> **Important:** On the free ngrok plan, the URL changes every time you restart ngrok. You will need to update the Cursor base URL setting each new session.

---

## Step 6 — Create a Virtual Key in LiteLLM

A virtual key is a scoped API key that Cursor uses to authenticate with LiteLLM. It is safer than using the master key directly.

1. Go to `http://localhost:4000/ui`
2. Click **Virtual Keys** in the left sidebar
3. Click **+ Create New Key**
4. Set:
   - **Key Name:** `cursor-dev-key`
   - **Models:** All Models
5. Click **Create Key**
6. **Copy the key immediately** — it will not be shown again

---

## Step 7 — Configure Cursor

### Open Cursor Settings → Models

### Enter the Virtual Key

- Find the **OpenAI API Key** section
- Paste your virtual key from Step 6 into the key field
- Toggle the **OpenAI API Key** switch to **ON**

### Override the Base URL

- Find **Override OpenAI Base URL** and toggle it **ON**
- Paste your ngrok URL with `/cursor` appended:

```
https://abc123.ngrok-free.app/cursor
```

> The `/cursor` suffix is required by LiteLLM's Cursor integration. See: https://docs.litellm.ai/docs/tutorials/cursor_integration

### Add Custom Models

Click **+ Add Custom Model** for each of the following (these exact names must match `model_name` in `litellm-config.yaml`):

- `gpt-4.1`

Enable the toggle next to each model after adding it.

---

## Step 8 — Test the Integration

1. Open Cursor chat with **Cmd+L** (Ask mode)
2. Select `gpt-4.1` from the model dropdown
3. Send a message: *"Summarize README.md file"*
4. You should receive a normal response

**Verify in LiteLLM Dashboard:**

1. Go to `http://localhost:4000/ui`
2. Click **Usage** in the sidebar
3. You should see the request logged with model name, tokens, cost, and latency

If the request appears the full pipeline is working correctly.

---

## Starting a New Session

Each time you restart your machine or stop the services, follow these steps to resume:

```bash
# 1. Start Docker Compose
docker compose up

# 2. In a new terminal, start ngrok
ngrok http 4000

# 3. Update Cursor base URL with the new ngrok HTTPS URL
# Cursor Settings → Models → Override OpenAI Base URL
```

---

## Stopping the Services

```bash
# Stop Docker Compose (keeps data)
docker compose stop

# Stop and remove containers (keeps database data in volume)
docker compose down

# Stop and remove everything including database (full reset)
docker compose down -v
```

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Dashboard won't load | Check Docker is running: `docker ps` |
| 400 Bad Request in ngrok | Ensure `additional_drop_params: ["stream_options"]` is in config |
| Model name not valid | Use exact model names from `litellm-config.yaml` `model_name` field |
| ngrok connection refused | Ensure Docker Compose is running before starting ngrok |
| Named models unavailable | Cursor Pro plan required for custom model selection |
| Cost shows $0.00 | Add `model_info` pricing block to config (optional) |

---

## Reference Links

- LiteLLM Documentation: https://docs.litellm.ai
- LiteLLM Cursor Integration: https://docs.litellm.ai/docs/tutorials/cursor_integration
- LiteLLM Docker Setup: https://docs.litellm.ai/docs/proxy/deploy
- ngrok Documentation: https://ngrok.com/docs
- Neon PostgreSQL: https://neon.tech/docs
- Cursor Models & Pricing: https://cursor.com/docs/models
