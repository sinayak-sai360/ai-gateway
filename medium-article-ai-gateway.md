# Building an Enterprise AI Gateway: Unified Multi-Provider LLM Access on Kubernetes

*A practical guide to deploying a centralized API gateway for managing Gemini, Claude, and Llama models with per-user rate limiting, cost tracking, and enterprise authentication*

---

## The Problem

Enterprise teams adopting AI face a common challenge: multiple teams want access to different LLM providers, each with its own API format, authentication mechanism, and pricing model. Without centralization, you end up with:

- API keys scattered across teams and repos
- No visibility into who's using what and how much it costs
- No ability to enforce usage limits or budgets
- Different integration patterns for each provider
- Security gaps from direct API key distribution

The solution is an **AI Gateway** — a reverse proxy that sits between your users and the model providers, providing a single endpoint with unified authentication, rate limiting, cost tracking, and multi-provider routing.

## Architecture Overview

The gateway we'll describe runs on **Google Kubernetes Engine (GKE)** using **Apache APISIX** as the API gateway. It routes requests to multiple providers through **Vertex AI**, which gives us a single billing relationship and consistent infrastructure.

```
┌─────────────────────────────────┐
│         End Users               │
│  (IDE agents, Office add-ins,   │
│   API clients, dashboards)      │
└──────────┬──────────────────────┘
           │
    ┌──────▼──────────────────────┐
    │   External Load Balancer    │
    │   (TLS termination at       │
    │    gateway level)           │
    └──────┬──────────────────────┘
           │
    ┌──────▼──────────────────────┐
    │   API Gateway (APISIX)      │
    │   ┌──────────────────────┐  │
    │   │ Authentication       │  │
    │   │ Rate Limiting        │  │
    │   │ Request Transform    │  │
    │   │ Response Logging     │  │
    │   │ Cost Tracking        │  │
    │   └──────────────────────┘  │
    └──┬────────┬────────┬────────┘
       │        │        │
  ┌────▼───┐ ┌──▼───┐ ┌──▼────┐
  │Gemini  │ │Claude│ │Llama  │
  │(OpenAI │ │(raw  │ │(OpenAI│
  │ compat)│ │ API) │ │compat)│
  └────────┘ └──────┘ └───────┘
```

## Why APISIX?

We chose Apache APISIX over alternatives like Kong, Envoy, or custom Nginx configurations for several reasons:

- **Lua scripting** — APISIX's `serverless-pre-function` and `serverless-post-function` plugins let you inject custom Lua code at any phase of the request lifecycle. This is critical for the complex request transformations needed for multi-provider routing.
- **etcd-backed configuration** — All routes, plugins, and consumers are stored in etcd, not in config files. Changes take effect immediately without restarts.
- **Plugin ecosystem** — Built-in plugins for CORS, rate limiting, logging, and authentication reduce the amount of custom code needed.
- **Performance** — Built on OpenResty/Nginx, APISIX handles high concurrency with minimal overhead.

## Multi-Provider Routing

The core challenge is that each provider uses a different API format:

| Provider | API Format | Endpoint Style |
|----------|-----------|----------------|
| Google Gemini | OpenAI-compatible | Regional endpoints |
| Anthropic Claude | Anthropic Messages API (via Vertex rawPredict) | rawPredict wrapper |
| Meta Llama | OpenAI-compatible | Regional endpoints |

### The OpenAI-Compatible Endpoint

We expose a single OpenAI-compatible endpoint (`/openai/v1/chat/completions`) that accepts standard OpenAI request format. The gateway inspects the `model` field and routes accordingly:

```json
{
  "model": "google/gemini-2.5-flash",
  "messages": [{"role": "user", "content": "Hello"}],
  "max_tokens": 100
}
```

The routing logic runs in APISIX's access phase as a Lua pre-function:

1. **Model detection** — Extract the model name from the request body
2. **Schema cleanup** — Strip fields that Vertex doesn't support (e.g., `logprobs`, `parallel_tool_calls`, `$schema` in tool definitions)
3. **Provider routing** — Based on the model prefix:
   - `google/*` → Vertex AI OpenAI-compatible endpoint
   - `anthropic/*` → Vertex AI rawPredict (with format conversion)
   - `meta/*` → Vertex AI OpenAI-compatible endpoint (different region)
4. **Token exchange** — Swap the user's JWT for a GCP access token

### Anthropic Format Conversion

Claude models on Vertex AI require the Anthropic Messages API format, not OpenAI format. The gateway converts on-the-fly:

**OpenAI format (input):**
```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "messages": [
    {"role": "system", "content": "You are helpful"},
    {"role": "user", "content": "Hello"}
  ]
}
```

**Anthropic format (sent to Vertex):**
```json
{
  "anthropic_version": "vertex-2023-10-16",
  "system": "You are helpful",
  "messages": [
    {"role": "user", "content": "Hello"}
  ],
  "max_tokens": 8192
}
```

**OpenAI format (returned to user):**
```json
{
  "choices": [{
    "delta": {"role": "assistant", "content": "Hello!"},
    "finish_reason": "stop"
  }],
  "model": "anthropic/claude-sonnet-4-6",
  "usage": {"prompt_tokens": 12, "completion_tokens": 3}
}
```

The conversion handles tool calls, multi-turn conversations with tool results, and streaming responses — all transparently to the client.

### Regional Routing

Different model providers may be available in different cloud regions. The gateway handles this through host-switching in APISIX's `before_proxy` phase:

- **Gemini 2.5 models** → `us-central1-aiplatform.googleapis.com`
- **Gemini 3.x preview models** → `aiplatform.googleapis.com` (global endpoint)
- **Claude models** → `us-east5-aiplatform.googleapis.com`
- **Llama models** → `us-east5-aiplatform.googleapis.com`

When preview models graduate to GA, the routing can be updated in a configuration file without code changes.

## Authentication

The gateway supports two authentication modes for different user populations:

### Engineering Teams: JWT via Azure AD

Developers authenticate using Azure AD interactive login. A CLI script handles the OAuth flow and returns a JWT:

```bash
./get-token.sh --tier standard
export APISIX_TOKEN="eyJ..."
```

The gateway validates the JWT in a Lua pre-function:

1. Decode the JWT header and payload
2. Check expiry
3. Validate the issuer against the Azure AD tenant
4. Fetch JWKS from Azure AD (cached for 1 hour in shared memory)
5. Verify the signature using the x5c certificate
6. Map the JWT audience to a consumer tier

**Tier mapping:**

| Azure AD App Registration | Consumer Tier | Purpose |
|--------------------------|---------------|---------|
| App A | standard-developer | Regular developers |
| App B | elevated-user | Power users, team leads |
| App C | unlimited-admin | Admin users, no limits |

Users are assigned to tiers by adding them to the corresponding Enterprise App in Azure AD. No gateway configuration change needed.

### Office Add-in Users: API Key via Redis

For non-technical users (e.g., finance teams using Claude for Excel), the gateway uses simple API key authentication. Keys are stored in Redis and managed via a CLI tool:

```bash
./manage-keys.sh create --department finance --limit 1000000
# Output: fin-a1b2c3d4e5f6...
```

The key is entered once in the add-in settings. The gateway validates it against Redis on each request.

## Per-Model Rate Limiting

Rate limiting is enforced per-user, per-model, per-day using Redis counters. This prevents any single user from consuming the entire budget for an expensive model.

**Redis key format:** `rate-limit:{tier}:{email}:{model}:{date}`

### How It Works

1. **Pre-request check** — Before proxying, the gateway reads the current token count from Redis. If the user has exceeded their daily limit for the requested model, it returns a `429` with a clear message.

2. **Post-response increment** — After a successful response, the gateway extracts the token count from the response body (or SSE stream) and increments the Redis counter asynchronously using `ngx.timer.at()`.

3. **Automatic reset** — Keys have a 25-hour TTL, so they expire automatically after midnight UTC.

### Token Extraction Challenges

Extracting token counts from streaming responses is tricky. The gateway uses a `body_filter` phase plugin that:

- Scans response chunks for `total_tokens`, `totalTokenCount`, or `prompt_tokens` + `completion_tokens` patterns
- Extracts the values **before** any response modifications (like stripping provider-specific metadata)
- Writes to Redis asynchronously to avoid adding latency

For non-OpenAI responses (e.g., Anthropic's rawPredict), the interceptor function extracts `input_tokens` and `output_tokens` from the Anthropic response format.

## Cost Tracking

Every request is logged to BigQuery with:

- Timestamp, user email, model name
- Prompt tokens, completion tokens, total tokens
- HTTP status, latency
- Consumer tier, route name

A cost calculator maps token counts to provider pricing:

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|-------|----------------------|------------------------|
| gemini-2.5-flash-lite | $0.10 | $0.40 |
| gemini-2.5-flash | $0.30 | $2.50 |
| gemini-2.5-pro | $1.25 | $10.00 |
| claude-haiku-4-5 | $0.25 | $1.25 |
| claude-sonnet-4-6 | $3.00 | $15.00 |
| claude-opus-4-6 | $5.00 | $25.00 |
| llama-4 | $0.27 | $0.85 |

A Grafana dashboard visualizes daily costs by model, tier, and user — giving finance teams clear visibility into AI spend.

## Office Add-in Integration

One of the more interesting use cases is integrating with **Claude for Excel and PowerPoint** — Anthropic's enterprise Office add-ins. The add-ins connect to an LLM gateway using the Anthropic Messages API format.

### Key Challenges Solved

**Streaming on Mac vs Windows:** The add-in uses WebView2 on Windows (Edge-based) and WebKit on Mac (Safari-based). These handle Server-Sent Events differently. The gateway sends an immediate `ping` event to keep the connection alive while waiting for the model's first response chunk. For Mac clients that still have issues with SSE parsing, the gateway detects the user-agent and falls back to non-streaming responses.

**Anthropic Version Headers:** Vertex AI requires `anthropic_version: "vertex-2023-10-16"` while the add-in sends `anthropic_version: "2023-06-01"`. The gateway rewrites this in a rewrite-phase plugin.

**Beta Flags:** The add-in sends `anthropic_beta` flags that Vertex AI doesn't support. The gateway strips these from the request body before forwarding.

**CORS:** The add-in's frontend runs on `pivot.claude.ai` and makes cross-origin requests to the gateway. CORS headers are handled in a global rule that echoes back the requested headers.

## TLS Certificate Management

The gateway uses **Let's Encrypt** certificates managed by **cert-manager** in the Kubernetes cluster. The setup uses DNS-01 challenges via DNS, which works even for internal domain names.

**Key insight:** If your Kubernetes cluster's internal DNS doesn't resolve public TXT records (common in enterprise environments), cert-manager's propagation check will fail. The fix is to configure cert-manager to use public DNS resolvers for propagation checks:

```
--dns01-recursive-nameservers=8.8.8.8:53,1.1.1.1:53
--dns01-recursive-nameservers-only
```

A daily CronJob syncs the renewed certificate from the Kubernetes secret to the gateway's SSL configuration.

## Configuration Management

All configurable parameters — model limits, allowed models, pricing, tier mappings — are maintained in a single JSON configuration file:

```json
{
  "models": {
    "allowed": [
      {
        "id": "google/gemini-2.5-flash",
        "provider": "google",
        "region": "us-central1",
        "endpoint_type": "openai-compat",
        "enabled": true
      }
    ]
  },
  "tiers": {
    "standard-developer": {
      "limits_per_model_per_day": {
        "gemini-2.5-flash": xxxxxxx,
        "claude-sonnet-4-6": xxxxxx
      }
    }
  },
  "finance": {
    "aggregate_token_limit_per_day": xxxxxxxx
  }
}
```

A deployment script reads this file and applies changes to the gateway with:
- Pre-flight validation
- Automatic backup before changes
- Dry-run mode for previewing
- Per-route rollback on failure
- Post-apply health checks

## Disaster Recovery

The gateway's state lives in three places:

1. **etcd** — Routes, global rules, SSL certificates, consumers
2. **Redis** — Rate limit counters, API keys
3. **Kubernetes** — Deployments, services, config maps, secrets

A backup script exports all three to a portable format (JSON + YAML) with cluster-specific metadata stripped. A restore script can rebuild the entire gateway on a new cluster in under 30 minutes.

## Lessons Learned

**1. Large request bodies break everything.** AI coding agents send massive requests (50KB+ with tool definitions and conversation history). Nginx's default `client_body_buffer_size` (8-16KB) causes the body to be written to a temp file, which breaks Lua functions that call `ngx.req.get_body_data()`. Always set `client_body_buffer_size` to at least 10MB and add file-read fallbacks in all Lua body-reading functions.

**2. Streaming is harder than it looks.** Different clients handle SSE differently. Some need an immediate ping event to keep the connection alive. Some can't parse padded SSE lines. Some timeout if the first chunk takes too long. Having both streaming and non-streaming paths with client-detection logic is essential.

**3. Helm chart configs don't always stick.** Some APISIX Helm chart settings (like `ssl.enable`) get reset on upgrades. Having a post-upgrade verification script that checks critical settings is important for production stability.

**4. Provider APIs have hidden differences.** Vertex AI's rawPredict endpoint requires `anthropic_version: "vertex-2023-10-16"` — not the standard Anthropic version. Beta flags supported by the direct Anthropic API aren't supported on Vertex. These differences only surface in production when different clients send different request formats.

**5. Rate limiting at the token level is better than request level.** A single request can consume 1,000 or 100,000 tokens depending on the prompt size and response length. Request-based rate limiting doesn't prevent a single large request from consuming the entire budget.

## Summary

An enterprise AI gateway isn't just a proxy — it's the control plane for your organization's AI consumption. By centralizing access through a gateway, you gain:

- **Unified endpoint** — One URL, one auth system, multiple providers
- **Cost visibility** — Know exactly who's spending how much on which models
- **Budget control** — Per-user, per-model limits prevent runaway costs
- **Security** — No API keys distributed to end users
- **Flexibility** — Add new models or providers without client changes
- **Compliance** — All requests logged for audit

The setup described here handles 100+ users across engineering and finance teams, routing to Gemini, Claude, and Llama models through Vertex AI, with per-model rate limiting, BigQuery cost analytics, and integration with both coding agents and Office add-ins.

---

*This article describes a real-world production deployment pattern. The specific implementation details (IP addresses, keys, tenant IDs) have been generalized. The architecture is provider-agnostic and can be adapted for any combination of LLM providers and cloud platforms.*

*Technologies used: Apache APISIX, Google Kubernetes Engine, Vertex AI, Redis, BigQuery, cert-manager, Azure AD, Let's Encrypt*
