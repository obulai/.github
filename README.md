# Obul

Universal API gateway for the agent economy. One key, automatic payments, every service.

## What is Obul?

Obul is a pay-per-use API proxy that gives AI agents and developers unified access to x402-enabled web services. It handles [x402](https://www.x402.org/) payment discovery and negotiation automatically — no crypto wallets, no subscriptions, no per-vendor accounts. Route any HTTP request through Obul and it takes care of the rest.

## How it works

Any HTTP request can be proxied through Obul by rewriting the URL:

```
https://api.example.com/v1/data
→ https://proxy.obul.ai/proxy/https/api.example.com/v1/data
```

Obul intercepts upstream `402 Payment Required` responses, negotiates payment via the x402 protocol, and returns the final response — all in a single round-trip.

### Authentication

Include your API key in every request:

```bash
curl -X POST "https://proxy.obul.ai/proxy/https/x402.example.com/v1/endpoint" \
  -H "Content-Type: application/json" \
  -H "x-obul-api-key: $OBUL_API_KEY"
```

### Health check

```bash
curl "https://proxy.obul.ai/healthz" -H "x-obul-api-key: $OBUL_API_KEY"
# {"status":"ok"}
```

## Key features

- **Single API key** — one `OBUL_API_KEY` for all x402-enabled services
- **Automatic x402 payments** — proxy handles payment discovery, negotiation, and settlement
- **Pay-per-use** — no subscriptions, no minimums, pricing set by upstream endpoints
- **Consolidated billing** — one invoice, dollar-denominated
- **Scoped access control** — per-key spending caps and kill switches
- **Built for agents** — programmatic micropayments at internet speed

## Getting started

1. Sign up at [my.obul.ai](https://my.obul.ai)
2. Generate an API key
3. Set `export OBUL_API_KEY="your-key"` in your environment
4. Proxy requests through `https://proxy.obul.ai/proxy/{scheme}/{host}{path}`

## Links

- [Dashboard](https://my.obul.ai) — Sign up, manage keys, monitor usage
- [Obul Skills](https://github.com/obulai/obul-skills) — Skill definitions and integration docs for Obul-supported services
- [x402 Protocol](https://www.x402.org/) — The open payment standard powering Obul
