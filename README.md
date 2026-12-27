# PagePulse — Autonomous Web-Page, Price-Drop, Restock & ToS Change Monitor

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-stunlist1-pagepulse-36363f1c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-stunlist1-pagepulse-36363f1c)

**Live Service:** [https://pagepulse.stunlist.com](https://pagepulse.stunlist.com)

PagePulse is an autonomous recurring web-page monitor built on Cloudflare Workers + Cron Triggers (`*/15 * * * *`) for consumers, businesses, and AI agents.

## What It Does
- **SSRF-Protected Live Snapshots:** Blocks private, loopback, link-local, and cloud metadata IPs (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `::1`, `fc00::/7`) across initial URLs and redirects.
- **Price, Stock & Keyword Extraction:** Extracts currency prices (`$`, `€`, `£`, `USD/EUR/GBP`), availability signals (`in stock`, `out of stock`, `sold out`, `limited stock`), SHA-256 content fingerprints, and structured line diffs.
- **Autonomous 15-Minute Cron Monitors:** Create monitors with `any_change`, `price_drop`, `restock`, or `keyword` triggers. Receive Slack, Discord, or custom HTTP webhook alerts plus auto-generated JSON Feed 1.1 (`/feed.json`) and RSS 2.0 (`/feed.rss`) feeds.
- **Shareable Diff Permalinks:** Every check and alert generates a shareable `/diff/:id` URL (HTML + `?format=json`).

## Pricing
- **Free:** 5 live checks/day per IP, 2 active autonomous monitors (daily Cron), JSON/RSS feeds.
- **Pro Monthly ($9/mo):** 25 active monitors, 15-minute autonomous Cron checks, Slack/Discord/webhook alerts, instant `pp_live_` API key. [Subscribe Pro](https://buy.stripe.com/dRmaEW85B8HHcLc0400Fi0i)
- **Business Monthly ($29/mo):** 150 active monitors, 15-minute autonomous Cron checks, priority webhooks, team diff permalinks, instant `pp_live_` API key. [Subscribe Business](https://buy.stripe.com/eVq9ASadJ5vveTk2c80Fi0j)
- **AI Agents (x402 Pay-Per-Call):** `$0.01 USDC` (10,000 micro-USDC on Solana mainnet) on `POST /api/x402/check`, `POST /api/x402/diff`, and `POST /paid/mcp`.

## Agent Protocols
- **MCP (Streamable HTTP):** `https://pagepulse.stunlist.com/mcp` (`check_page`, `diff_page`, `create_monitor`, `get_monitor`, `get_stats`)
- **Paid MCP (x402):** `https://pagepulse.stunlist.com/paid/mcp`
- **A2A (JSON-RPC):** `https://pagepulse.stunlist.com/a2a` (Card: `https://pagepulse.stunlist.com/.well-known/agent-card.json`)
- **OpenAPI 3.1:** `https://pagepulse.stunlist.com/openapi.json`
- **llms.txt:** `https://pagepulse.stunlist.com/llms.txt`
- **x402 Manifest:** `https://pagepulse.stunlist.com/.well-known/x402`

## Quick Start
```bash
curl -X POST https://pagepulse.stunlist.com/api/check \
  -H "Content-Type: application/json" \
  -d '{"url": "https://clauseguard.stunlist.com"}'
```

Operated by Veu Now LLC (StunList).
