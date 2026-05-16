# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

AI Token Calculator — a Chinese-localized web tool for validating and calculating token consumption in AI models. It serves a pre-built React SPA via a Go (Gin) HTTP server.

## Build & Run

```bash
# Build
go build -ldflags "-w -s"

# Run (port 8080 by default)
./ai-token-calculator

# Set port
PORT=3000 ./ai-token-calculator

# Debug mode (serves from ./public/ instead of embedded assets)
DEBUG=on ./ai-token-calculator

# Test (no test files currently exist)
go test -v ./...
```

Docker:
```bash
docker compose up -d                          # pre-built image on port 8080
docker compose -f docker-compose.nginx.yml up  # nginx-served variant
```

## Architecture

Single-file Go application (`main.go`) that:

1. **Embeds the frontend** — `//go:embed public` bundles the `public/` directory (pre-built React SPA) into the binary at compile time.
2. **Serves via Gin** — listens on port 8080 (configurable via `PORT` env var). Routes: `GET /ping` (health check), everything else serves the static SPA. Middleware: gzip compression, panic recovery.
3. **Two modes** — `DEBUG=on` serves from local `./public/` for frontend dev iteration; default serves from the embedded filesystem.
4. **Graceful shutdown** — handles SIGINT/SIGTERM with 2-second timeout.

Frontend assets are pre-compiled and committed directly in `public/`. There is no frontend build pipeline in this repo.

## Key Dependencies

- `github.com/gin-gonic/gin` — HTTP framework
- `github.com/gin-contrib/gzip` — response compression
- `github.com/gin-contrib/static` — embedded/static file serving
- `github.com/bytedance/sonic` — JSON (used by Gin)

## CI/CD

GitHub Actions workflows in `.github/workflows/`:
- **release.yaml** — on push to `main`/`v*` tags: tests, GoReleaser builds (Darwin amd64/arm64, Linux multi-arch), Docker Hub push
- **codeql.yml** — CodeQL static analysis (daily + PRs)
- **codecov.yml** — test coverage reporting

Version is injected at build time via `-ldflags "-X main.Version={{ .Tag }}"`.
