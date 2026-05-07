# Deployment Guide

This guide covers every method of deploying Telebull Agent, from a quick global install to production-grade Docker and systemd setups.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Method 1: npm Global Install](#method-1-npm-global-install)
- [Method 2: Docker](#method-2-docker)
- [Method 3: Docker Compose](#method-3-docker-compose)
- [Method 4: From Source](#method-4-from-source)
- [systemd Service (VPS)](#systemd-service-vps)
- [Environment Variables](#environment-variables)
- [Health Check](#health-check)
- [Backup Strategy](#backup-strategy)
- [Updating](#updating)

---

## Prerequisites

Before deploying, make sure you have:

1. **Node.js 20+** (required by the `engines` field in `package.json`)
2. **npm** (ships with Node.js)
3. **Telegram API credentials** -- obtain `api_id` and `api_hash` from [my.telegram.org/apps](https://my.telegram.org/apps)
4. **LLM API key** -- from your chosen provider (Anthropic, OpenAI, Google, xAI, Groq, OpenRouter, Moonshot, Mistral, Cerebras, ZAI, MiniMax, Hugging Face, or Cocoon)
5. **Build tools** (only for source/Docker builds) -- `python3`, `make`, `g++` for native modules (`better-sqlite3`)

---

## Method 1: npm Global Install

The simplest deployment path. Suitable for personal use and quick testing.

```bash
# Install globally
npm install -g telebull

# Run the interactive setup wizard
telebull setup

# Start the agent
telebull start
```

The setup wizard will:
- Prompt for your Telegram API credentials
- Prompt for your LLM provider and API key
- Generate a TON wallet (or let you import one)
- Create `~/.telebull/config.yaml`

### First Run Authentication

On first launch, Telegram will send a login code to your phone. Enter it when prompted. If you have 2FA enabled, you will also be prompted for your password. After successful authentication, a session file is saved at `~/.telebull/` and subsequent launches will not require re-authentication.

---

## Method 2: Docker

The official Docker image is available on GitHub Container Registry.

### Pull and Run

```bash
docker run -d \
  --name telebull \
  --restart unless-stopped \
  -v telebull-data:/data \
  -p 7777:7777 \
  ghcr.io/telebullagent/telebull-agent
```

### Image Details

The Docker image uses a multi-stage build:

- **Build stage**: Node.js 20-slim with build tools (`python3`, `make`, `g++`), compiles the full project (SDK, backend via tsup, frontend via Vite)
- **Runtime stage**: Node.js 20-slim with production dependencies only. Build tools are purged after native module compilation
- **Data volume**: Mounted at `/data` (set via `TELEBULL_HOME=/data` in the image)
- **Entrypoint**: `node dist/cli/index.js`
- **Default command**: `start`
- **Exposed port**: `7777` (WebUI, when enabled)
- **Runs as**: non-root `node` user

### Interactive Setup with Docker

Since the first run requires interactive authentication with Telegram, run setup interactively first:

```bash
# Run setup interactively
docker run -it --rm \
  -v telebull-data:/data \
  ghcr.io/telebullagent/telebull-agent setup

# Then start the agent
docker run -d \
  --name telebull \
  --restart unless-stopped \
  -v telebull-data:/data \
  -p 7777:7777 \
  ghcr.io/telebullagent/telebull-agent
```

### Passing Configuration via Environment

For CI/CD and container orchestration, pass credentials as environment variables rather than baking them into a config file:

```bash
docker run -d \
  --name telebull \
  --restart unless-stopped \
  -e TELEBULL_API_KEY="sk-ant-..." \
  -e TELEBULL_TG_API_ID="12345678" \
  -e TELEBULL_TG_API_HASH="0123456789abcdef" \
  -e TELEBULL_TG_PHONE="+1234567890" \
  -e TELEBULL_WEBUI_ENABLED="true" \
  -v telebull-data:/data \
  -p 7777:7777 \
  ghcr.io/telebullagent/telebull-agent
```

Note: A `config.yaml` must still exist in the data volume with at minimum the non-overridden fields. Run `setup` first to create it.

---

## Method 3: Docker Compose

A practical `docker-compose.yml` for production deployment:

```yaml
version: "3.8"

services:
  telebull:
    image: ghcr.io/telebullagent/telebull-agent:latest
    container_name: telebull
    restart: unless-stopped
    ports:
      - "7777:7777"  # WebUI (remove if not using)
    volumes:
      - telebull-data:/data
    environment:
      - TELEBULL_WEBUI_ENABLED=true
      - TELEBULL_WEBUI_HOST=0.0.0.0  # Bind to all interfaces inside container
      # Optionally override credentials via env vars:
      # - TELEBULL_API_KEY=sk-ant-...
      # - TELEBULL_TG_API_ID=12345678
      # - TELEBULL_TG_API_HASH=0123456789abcdef
      # - TELEBULL_TG_PHONE=+1234567890

volumes:
  telebull-data:
    driver: local
```

### Using a Host Directory Instead of a Named Volume

If you prefer direct access to the data directory (for easier backups or config editing):

```yaml
volumes:
  - ~/.telebull:/data
```

### Commands

```bash
# Initial setup (interactive)
docker compose run --rm telebull setup

# Start in background
docker compose up -d

# View logs
docker compose logs -f telebull

# Stop
docker compose down

# Update to latest image
docker compose pull && docker compose up -d
```

---

## Method 4: From Source

For development or when you need to customize the agent.

```bash
# Clone the repository
git clone https://github.com/telebullagent/telebull-agent.git
cd telebull-agent

# Install dependencies (includes SDK workspace)
npm install

# Install frontend dependencies
cd web && npm install && cd ..

# Build everything: SDK -> backend (tsup) -> frontend (Vite)
npm run build

# Run setup wizard
node dist/cli/index.js setup

# Start the agent
node dist/cli/index.js start
```

### Development Mode

For active development with auto-reload:

```bash
# Backend with tsx watch
npm run dev

# Frontend dev server (separate terminal)
npm run dev:web
```

### Build Structure

The build process (`npm run build`) runs three steps in sequence:

1. `build:sdk` -- Compiles the `@telebull-agent/sdk` package in `packages/sdk/`
2. `build:backend` -- Compiles the main application with `tsup` to `dist/`
3. `build:web` -- Compiles the React frontend with Vite to `dist/web/`

The backend must build before the frontend because tsup cleans the output folder.

---

## systemd Service (VPS)

For running Telebull Agent as a persistent service on a Linux VPS.

### Create the Service File

```ini
# /etc/systemd/system/telebull.service

[Unit]
Description=Telebull AI Agent for Telegram
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=telebull
Group=telebull
WorkingDirectory=/home/telebull

# Using global npm install
ExecStart=/usr/bin/telebull start

# Or using source install:
# ExecStart=/usr/bin/node /home/telebull/telebull-agent/dist/cli/index.js start

Restart=on-failure
RestartSec=10

# Environment
Environment=NODE_ENV=production
Environment=TELEBULL_HOME=/home/telebull/.telebull
# Environment=TELEBULL_WEBUI_ENABLED=true

# Security hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=read-only
ReadWritePaths=/home/telebull/.telebull
PrivateTmp=true

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=telebull

[Install]
WantedBy=multi-user.target
```

### Enable and Start

```bash
# Create a dedicated user
sudo useradd -r -m -s /bin/bash telebull

# Copy config to the user's home
sudo -u telebull mkdir -p /home/telebull/.telebull
sudo cp ~/.telebull/config.yaml /home/telebull/.telebull/
sudo chown -R telebull:telebull /home/telebull/.telebull

# Install telebull globally (as root or with sudo)
sudo npm install -g telebull

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable telebull
sudo systemctl start telebull

# Check status
sudo systemctl status telebull

# View logs
sudo journalctl -u telebull -f
```

---

## Environment Variables

Complete list of environment variables recognized by Telebull Agent:

| Variable | Purpose | Default |
|----------|---------|---------|
| `TELEBULL_HOME` | Root data directory | `~/.telebull` |
| `TELEBULL_API_KEY` | LLM provider API key | from config |
| `TELEBULL_TG_API_ID` | Telegram API ID | from config |
| `TELEBULL_TG_API_HASH` | Telegram API hash | from config |
| `TELEBULL_TG_PHONE` | Telegram phone number | from config |
| `TELEBULL_WEBUI_ENABLED` | Enable WebUI (`"true"` / `"false"`) | from config |
| `TELEBULL_WEBUI_PORT` | WebUI port | `7777` |
| `TELEBULL_WEBUI_HOST` | WebUI bind address | `127.0.0.1` |
| `DEBUG` | Enable debug logging | unset |
| `VERBOSE` | Enable verbose logging | unset |
| `NODE_ENV` | Node.js environment | `"development"` |

Environment variables always take precedence over `config.yaml` values.

---

## Health Check

When the WebUI is enabled, a health endpoint is available:

```bash
curl http://localhost:7777/health
```

This can be used in Docker health checks:

```yaml
services:
  telebull:
    # ...
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:7777/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
```

Or in Kubernetes liveness/readiness probes.

---

## Backup Strategy

All persistent data is stored in the `~/.telebull/` directory (or `TELEBULL_HOME`). Regular backups of this directory are sufficient for full recovery.

### Critical Files

| Path | Contents | Sensitivity |
|------|----------|-------------|
| `config.yaml` | All configuration | Contains API keys |
| `wallet.json` | TON wallet mnemonic + keys | **Highly sensitive** (0600 perms) |
| `telebull_session/` | Telegram session | Grants account access |
| `memory.db` | Conversation memory + sessions (SQLite) | Contains chat history |
| `plugins/` | Installed plugins | Reproducible |
| `plugins/data/` | Plugin databases + secrets | May contain sensitive data |
| `workspace/` | Agent workspace files | User content |

### Backup Commands

```bash
# Simple backup
tar -czf telebull-backup-$(date +%Y%m%d).tar.gz ~/.telebull/

# Exclude transient files
tar -czf telebull-backup-$(date +%Y%m%d).tar.gz \
  --exclude='*.db-wal' \
  --exclude='*.db-shm' \
  ~/.telebull/

# Restore
tar -xzf telebull-backup-20260216.tar.gz -C ~/
```

### Docker Volume Backup

```bash
# Stop the container first for consistency
docker compose stop telebull

# Backup the volume
docker run --rm \
  -v telebull-data:/data \
  -v $(pwd):/backup \
  alpine tar -czf /backup/telebull-backup-$(date +%Y%m%d).tar.gz -C /data .

# Restart
docker compose start telebull
```

---

## Updating

### npm Global Install

```bash
npm update -g telebull
# Or install a specific version:
npm install -g telebull@0.5.2
```

### Docker

```bash
docker pull ghcr.io/telebullagent/telebull-agent:latest
docker stop telebull && docker rm telebull
docker run -d \
  --name telebull \
  --restart unless-stopped \
  -v telebull-data:/data \
  -p 7777:7777 \
  ghcr.io/telebullagent/telebull-agent
```

Or with Docker Compose:

```bash
docker compose pull
docker compose up -d
```

### From Source

```bash
cd telebull-agent
git pull origin main
npm install
cd web && npm install && cd ..
npm run build
# Restart the agent
```

### Version Pinning

For production stability, pin to a specific version tag:

```bash
# Docker
ghcr.io/telebullagent/telebull-agent:v0.5.2

# npm
npm install -g telebull@0.5.2
```
