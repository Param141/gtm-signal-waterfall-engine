## Verification Results & Local Setup

Adapted from [`debpalash/OpenGTM`](https://github.com/debpalash/OpenGTM), licensed under AGPL-3.0. The original [`LICENSE`](./LICENSE) is kept unchanged.

Local checks, run without paid API keys or live external services:

| Check | Result | Runtime |
|---|---|---|
| `docker compose config -q` (base, base + `lite`, base + `agent`; placeholder secrets) | ✅ passed ×3 | <1s each |
| `go build ./...` (`apps/backend-go`) | ✅ passed | 48.7s |
| `go vet ./...` | ✅ passed | 12.8s |
| `go test ./...` (unit tests, no database) | ❌ 136 packages pass, 22 with no tests, 1 failure: `TestParseMatchesPythonCorpus/dsn_folded_diagnostic` in `internal/dsnparse` | 52.6s |

Not run: integration tests (need `TEST_DATABASE_URL`), the web UI, the docs, and the browser-service tests.

To set up locally, see [Build and test in `AGENTS.md`](./AGENTS.md#build-and-test). In short: run `make build`, then `make test`. Docker Compose needs the secrets that `scripts/install.sh` generates.

# OpenGTM

**An open-source, self-hosted alternative to Clay.** Run your go-to-market workflow from prospecting to outreach.

[![Help OpenGTM win the OpenUI Buildathon. Upvote OpenGTM on the leaderboard.](docs/assets/buildathon.svg)](https://www.burnthechat.com/leaderboard/?project=861fb26b-50a7-4fc7-b121-cb6dfa8fa521)

<a href="https://raw.githubusercontent.com/debpalash/OpenGTM/main/docs/assets/opengtm-afterglow.mp4">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/afterglow.jpg">
    <img src="docs/assets/afterglow.webp" width="100%" alt="Watch OpenGTM map a CSV, compare companies, chart markets and check a source in the full Afterglow film.">
  </picture>
</a>

<p align="center">
  <a href="https://youtu.be/eWu3FDSttCQ"><b>▶ Watch teaser on YouTube</b></a> ·
  <a href="https://raw.githubusercontent.com/debpalash/OpenGTM/main/docs/assets/opengtm-afterglow-teaser.mp4">Teaser MP4 · 24s</a> ·
  <a href="https://raw.githubusercontent.com/debpalash/OpenGTM/main/docs/assets/opengtm-afterglow.mp4"><b>Full demo · 60s</b></a> ·
  <a href="#self-host-with-docker">Self-host</a>　 · 　
  <a href="apps/native/README.md#downloads">Desktop &amp; mobile</a>
</p>

## From a list to a campaign

| | |
|---|---|
| **Source** | Map a CSV or [Clay export](apps/docs/src/content/docs/guides/sourcing.md#migrating-a-clay-export). |
| **Enrich** | Choose [providers](docs/web-providers.md), preview costs and test one row. Provider fees apply. |
| **Reach out** | Check citations, edit drafts and sync to your CRM. |

## Browser demo

100 companies, five drafts, no keys. Use Bun and Node.js 24, then open [localhost:4321/try/](http://localhost:4321/try/).

```sh
cd apps/docs
bun install --frozen-lockfile
bun run dev
```

## Self-host with Docker

Requires Docker Compose 2.24+ and 4 GB RAM.

```sh
git clone https://github.com/debpalash/OpenGTM.git
cd OpenGTM
./scripts/install.sh
```

On Windows, use `.\scripts\install.ps1`. Use the token from `docker compose logs api-go` to [set up](http://localhost:3000/setup) before public access.

[Production checklist](apps/docs/src/content/docs/self-hosting/production.md) · [Backups](docs/operations/release-rehearsals.md#operator-procedures) · [Upgrade from v3](docs/operations/release-rehearsals.md#upgrade-from-v300) · [MCP](apps/docs/src/content/docs/integrations/mcp.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [AGPL-3.0](LICENSE)

Strategic sponsor · [Spicrawl](https://app.spicrawl.com/signup?utm_source=opengtm&utm_medium=github_readme&utm_campaign=strategic_sponsor&utm_content=signup)
