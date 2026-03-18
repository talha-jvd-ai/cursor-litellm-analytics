# Future Enhancements

This document outlines potential improvements and extensions to the Cursor LiteLLM Analytics project beyond the current phase.

---

## Cursor `/metrics` Slash Command 

A future enhancement would be a custom Cursor slash command that queries the LiteLLM API and displays a metrics summary directly inside the Cursor chat window, without needing to open the dashboard.

### How It Would Work

Create a file at `.cursor/commands/metrics.md`:

```markdown
# /metrics

Fetch and display LiteLLM usage analytics for the current session.

## Steps
1. Call GET http://localhost:4000/global/spend/report with Authorization: Bearer sk-cursor-analytics-2026
2. Format the response as a table showing model, tokens, cost, and latency
3. Display the summary in the chat window
```

When a developer types `/metrics` in Cursor chat, it would show something like:

```
LiteLLM Usage Summary (Today)

Model                        Requests   Tokens    Cost
claude-sonnet-4-5-20250929   12         145,230   $0.43
claude-haiku-4-5-20251001    8          62,100    $0.06
gpt-4.1                      5          28,900    $0.23

Total: 25 requests | 236,230 tokens | $0.72
```

### Why It Was Deferred

For the MVP scope, the built-in LiteLLM dashboard provides all the analytics needed. The slash command adds implementation complexity (Cursor command format, API authentication, response formatting) without significantly changing the evaluation outcome.

> Reference: https://cursor.com/blog/agent-best-practices — Cursor Commands documentation

---

## Static ngrok Domain

The free ngrok tier generates a new URL every session, requiring Cursor's base URL to be updated each time. A static domain would eliminate this friction.

**Options:**
- **ngrok paid plan** (~$10/month) — provides a persistent custom subdomain
- **Cloudflare Tunnel** (free) — requires a domain name but provides a permanent URL

With a static URL, Cursor configuration is set once and never needs changing.

---

## Budget Alerts

LiteLLM supports setting spend limits and alerts per virtual key or team. This would prevent unexpected API costs during heavy evaluation sessions.

```yaml
# In litellm-config.yaml
general_settings:
  master_key: sk-cursor-analytics-2026
  max_budget: 10.0          # Hard limit of $10 total
  budget_duration: "30d"    # Reset monthly
```

> Reference: https://docs.litellm.ai/docs/proxy/users
