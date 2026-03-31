# Caddy + Cloudflare DNS

Custom Caddy build with Cloudflare DNS plugin for automatic SSL via DNS challenge. Optimized for LLM API relay with streaming support.

## Features

- Caddy + Cloudflare DNS plugin (supports `cfut_` token format)
- HTTP/2 + HTTP/3 frontend, HTTP/1.1 backend transport
- LLM proxy snippet with large body + long timeout for streaming
- Security headers (HSTS, nosniff, etc.)
- gzip/zstd compression

## Quick Start

```bash
cp .env.example .env
# Edit .env with your Cloudflare API token
docker compose up -d
```

## Bare Metal

```bash
xcaddy build --with github.com/caddy-dns/cloudflare@latest
cp Caddyfile /etc/caddy/Caddyfile
systemctl reload caddy
```
