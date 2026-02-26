# OBuL.ai

Universal API gateway for the agent economy. One key, automatic payments, every service.

## What is OBuL?

OBuL is a pay-per-use API proxy that gives AI agents and developers unified access to premium web services. It handles [x402](https://www.x402.org/) payments automatically — no crypto wallets, no subscriptions, no per-vendor accounts.

## How it works

1. Get an API key at [my.obul.ai](https://my.obul.ai)
2. Route requests through `https://proxy.obul.ai/proxy/{scheme}/{host}{path}`
3. OBuL negotiates x402 payments on your behalf
4. You get one consolidated bill in dollars

```bash
curl -X POST "https://proxy.obul.ai/proxy/https/api.example.com/v1/data" \
  -H "x-obul-api-key: $OBUL_API_KEY"
```

## Available services

| Service | What it does | Price |
|---|---|---|
| **Browserbase** | Headless browser automation | $0.001–$0.05/op |
| **Firecrawl** | Web scraping and data extraction | $0.001–$0.002/op |
| **CoinGecko** | Crypto market data (250+ networks) | $0.01/req |
| **Zapper** | Multi-chain portfolio and DeFi data (60+ chains) | $0.005/req |
| **MiniMax M2.5** | LLM with 200K context window | $0.001/req |
| **x-search** | X/Twitter data without developer account | $0.001/op |

## Key features

- **Single API key** across all integrated services
- **Pay-per-use** — no subscriptions, no minimums
- **Consolidated billing** — one invoice, dollar-denominated
- **Scoped access control** — per-key spending caps and kill switches
- **Zero crypto friction** — no wallets, no gas fees, no USDC transfers
- **Built for agents** — programmatic access at internet speed

## Repositories

- [`obul-skills`](https://github.com/obulai/obul-skills) — Skill definitions and integration docs for all OBuL-supported services

## Links

- [Dashboard](https://my.obul.ai) — Sign up, manage keys, monitor usage
- [x402 Protocol](https://www.x402.org/) — The open payment standard powering OBuL
