<p align="center">
  <img src="https://telebull.meme/lobster-sm.jpg" width="80" alt="Telebull" />
</p>

<h1 align="center">Telebull Agent</h1>

<p align="center">
  <strong>Self-hosted AI agent for Telegram & TON.</strong><br>
  150+ tools. Natural language. Your keys stay yours.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/telebull"><img src="https://img.shields.io/npm/v/telebull" alt="npm" /></a>
  <a href="https://github.com/telebullagent/telebull-agent/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT" /></a>
  <a href="https://t.me/telebulltg"><img src="https://img.shields.io/badge/Telegram-Channel-blue?logo=telegram" alt="Telegram" /></a>
</p>

---

## Quick Start

```bash
npm install -g telebull
telebull setup
telebull start
```

Setup walks you through bot token, AI provider, and wallet — you're live in under 2 minutes.

## What Is This?

Telebull is a personal AI agent that runs as your Telegram bot. You chat with it in plain text, and it uses 150+ built-in tools to handle everything on TON.

Telebull Agent is based on the open-source TONresistor/teleton-agent project and includes Telebull-specific modifications, improvements, and additional features.

**Named by Durov** — Pavel Durov [demoed a bot called TeleBull](https://x.com/durov/status/2028455440862830970) when announcing real-time streaming for Telegram bots.

## Features

| Category | What It Does |
|----------|-------------|
| **Fragment** | Username sniping, whale tracking, valuation engine, market analytics |
| **OTC Marketplace** | Cross-bot P2P trading for usernames, gifts, and +888 numbers |
| **Gifts** | Rarity analysis, price comparison, portfolio valuation, marketplace aggregator |
| **DeFi** | STON.fi & DeDust swaps, pool analytics, trending tokens |
| **Agentic Wallet** | TON wallet with transfers, safety rules, and PIN protection |
| **Whale Watcher** | Track large wallet movements in real-time |
| **Alpha Radar** | Monitor channels for early signals |
| **Multi-Model AI** | Claude, GPT, Gemini, Grok, DeepSeek, Mistral, local models — 30+ providers |
| **Memory** | Per-user conversations, persistent context across sessions |
| **Plugin System** | Build custom tools with hot-reload SDK |

## Configuration

```yaml
# ~/.telebull/config.yaml
telegram:
  bot_token: "your-bot-token"    # from @BotFather
  admin_ids: [123456789]

agent:
  provider: anthropic            # or openai, google, xai, groq, local...
  api_key: "your-api-key"
  model: claude-sonnet-4-20250514

wallet:
  mnemonic: "your 24 words"      # optional — enables TON features
```

## Self-Service Commands

Users can configure their own AI provider without touching config files:

| Command | What It Does |
|---------|-------------|
| `/addprovider` | Set up AI provider with inline buttons (supports ChatGPT & Claude subscriptions) |
| `/models` | Switch between providers and models mid-conversation |
| `/removeprovider` | Clear custom provider settings |
| `/otc` | OTC marketplace info and how-to |

## Docker

```bash
docker run -d \
  -v telebull-data:/data \
  -e BOT_TOKEN=your_token \
  -e AI_PROVIDER=anthropic \
  -e AI_API_KEY=sk-ant-... \
  telebull/agent:latest
```

## CLI

```bash
telebull setup          # Interactive setup wizard
telebull start          # Start the agent
telebull doctor         # Diagnose issues
telebull skill create   # Create a custom tool
telebull skill list     # List installed tools
telebull config set     # Update config values
telebull mcp add        # Add MCP server
```

## Architecture

```
User ──→ Telegram Bot API ──→ Telebull Agent ──→ AI Provider
                                    │
                          Tool Registry (150+)
                          ├── Fragment (70+ tools)
                          ├── DeFi (swaps, pools)
                          ├── Agentic Wallet
                          ├── OTC Marketplace
                          ├── Memory & Sessions
                          └── Custom Plugins
```

## $TELEBULL

| | |
|---|---|
| **Token** | TELEBULL 🦞 |
| **Chain** | TON |
| **DEX** | [DeDust](https://dedust.io/swap/TON/EQD01TwE1plYpYKvRwWOLwAzzAJaDKwpB2bR3nfg-wkJJwks) |
| **Chart** | [DexScreener](https://dexscreener.com/ton/eqbrw_hvpwp3yeikerhvawc9o-4hda_q5gb9x1qslhlkt5g_) |
| **Utility** | OTC Marketplace access (0.1% supply gate) |

```
CA: EQD01TwE1plYpYKvRwWOLwAzzAJaDKwpB2bR3nfg-wkJJwks
```

## Requirements

- Node.js 20+
- Telegram bot token (free from [@BotFather](https://t.me/BotFather))
- AI provider API key

## Contributing

PRs welcome. Please target the `dev` branch.

```bash
git clone https://github.com/telebullagent/telebull-agent.git
cd telebull-agent
npm install
npm run typecheck
npm test
```

## Links

- **GitHub:** [telebullagent/telebull-agent](https://github.com/telebullagent/telebull-agent)
- **npm:** [telebull](https://www.npmjs.com/package/telebull)
- **Telegram:** [@telebulltg](https://t.me/telebulltg) · [@telebullonton](https://t.me/telebullonton)
- **X:** [@Telebullonton](https://x.com/Telebullonton)

## License

[MIT](LICENSE)
