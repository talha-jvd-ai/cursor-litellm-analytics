# LiteLLM Dashboard Guide

Complete guide to using the LiteLLM Admin Dashboard to analyze model usage, cost, latency, and performance across your Cursor chat sessions.

---

## Accessing the Dashboard

With Docker Compose running, open your browser and go to:

```
http://localhost:4000/ui
```

**Login credentials:**
- **Username:** `admin`
- **Password:** Your `LITELLM_MASTER_KEY` value (e.g. `sk-cursor-analytics-2026`)

> Reference: https://docs.litellm.ai/docs/proxy/ui

---

## Dashboard Overview

The left sidebar contains the main navigation sections:

| Section | Purpose |
|---|---|
| **Usage** | View all requests, costs, token counts, and latency per model |
| **Virtual Keys** | Manage API keys used by Cursor |
| **Models** | View and manage registered models |
| **Logs** | Detailed request/response logs |
| **Teams** | Team-level usage tracking (optional) |

---

## Usage Tab — The Core Analytics View

This is the primary tab for evaluating model performance. Navigate to **Usage** in the left sidebar.

### What Each Column Means

| Column | Description |
|---|---|
| **Date** | Timestamp of the request (your local timezone) |
| **Type** | Source of the request — `User API Key` means it came from Cursor via your virtual key |
| **Model** | The model name that handled the request (matches your `model_name` in config) |
| **Tokens** | Total tokens used — includes both prompt (input) and completion (output) tokens |
| **Cost** | Estimated cost in USD for the request based on provider pricing |

### Filtering by Date Range

Use the date picker at the top of the Usage tab to filter requests by time period. This is useful for:
- Viewing only today's sessions
- Comparing usage across specific days
- Generating a clean view to share with Anna

### Filtering by Model

You can filter the usage table by model name to isolate metrics for a specific model. This makes it easy to compare:
- How many tokens Claude Sonnet used vs GPT-4.1
- Which model costs more per request
- Which model had the most requests

---

## Analyzing Model Performance

### Comparing Costs Across Models

To compare cost efficiency between models:

1. Send the same prompt to each model in Cursor Ask mode (switch the model dropdown)
2. Go to the Usage tab
3. Look at the **Cost** column for each request
4. Models with lower cost per similar token count are more cost-efficient

**Example comparison:**
```
claude-haiku-4-5-20251001  → ~$0.002 per request (cheaper, faster)
claude-sonnet-4-5-20250929 → ~$0.012 per request (more capable)
gpt-4.1                    → ~$0.008 per request (balanced)
```

### Analyzing Token Usage

Token counts reveal how much context each model consumes:

- **High prompt tokens** = Cursor is sending a lot of code context
- **High completion tokens** = The model is generating verbose responses
- **Total tokens** = What you are billed for

For the same task, a model using fewer tokens while producing quality output is more efficient.

### Understanding Latency

Latency is not shown directly in the Usage tab column view but is visible in the **Logs** section per request. Lower latency models respond faster in Cursor chat.

---

## Logs Tab — Detailed Request View

Navigate to **Logs** in the sidebar for per-request detail including:

- Full request and response metadata
- Exact token counts (prompt vs completion split)
- Response time
- Error details for failed requests
- The virtual key used

This is particularly useful for debugging failed requests or understanding why a specific request cost more than expected.

---

## Models Tab — Registered Model Overview

Navigate to **Models** in the sidebar to see:

- All models registered in your `litellm-config.yaml`
- Public Model Name (what Cursor sends)
- LiteLLM Model Name (what gets forwarded to the provider)
- Pricing information per model
- A **Test Connection** button to verify each model is reachable

If a model shows a failed test connection, check that the corresponding API key is correctly set in your `.env` file.

---

## Virtual Keys Tab — Key Management

Navigate to **Virtual Keys** in the sidebar to:

- View all keys created
- See spend per key
- Edit model access for a key
- Delete or rotate keys

The key labelled `cursor-dev-key` is the one Cursor uses. You can see exactly how much spend has been attributed to Cursor sessions via this key.

---

## What to Look for in an Evaluation Session

When running a model comparison session with Anna, use these metrics to draw conclusions:

**Cost efficiency** — For similar prompts, which model costs less per token?

**Token efficiency** — Which model gives useful answers with fewer tokens?

**Reliability** — Which model had zero failed requests (shown in Logs as errors)?

**Response quality** — Subjective, but pair with the metrics above for a full picture

---

## Resetting Analytics Data

If you want to start from a clean slate:

```bash
# Stop Docker and remove the database volume (all logs will be deleted)
docker compose down -v

# Restart fresh
docker compose up
```

You will need to recreate your virtual key after a full reset.

Alternatively, use the **date filter** in the Usage tab to view only a specific session's data without deleting anything.

---

## Reference Links

- LiteLLM Spend Tracking: https://docs.litellm.ai/docs/proxy/cost_tracking
- LiteLLM UI Documentation: https://docs.litellm.ai/docs/proxy/ui
- LiteLLM Usage Analytics: https://docs.litellm.ai/docs/proxy/customer_usage
