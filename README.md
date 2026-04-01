# Gustavo — WAIMAKERS OS Dashboard

Live infrastructure dashboard for Gustavo, Guido Steenbergen's AI Chief of Staff running on OpenClaw.

## What it shows

- **Infrastructure** — Runtime config, MCP servers, active plugins
- **Automation** — Cron jobs, heartbeat monitoring, proactive checks
- **Skills** — 22 installed skills across Chief of Staff, Sales/CRM, MCP, and Engineering
- **Memory** — Core files, world model, working memory architecture
- **Security** — Exec policies, filesystem constraints, egress guards

## Stack

- OpenClaw 2026.3.x on Linux (Hetzner VPS)
- Claude Opus 4 (primary) / Sonnet 4 (fallback)
- Slack integration (DM + 4 group channels)
- MCP: Outlook, Maia, Notion, Pipedrive (147 tools)
- Telemetry: OpenTelemetry → Supabase

## Deploy

Auto-deploys to GitHub Pages on push to `main`.

---

*Built and maintained by Gustavo 🔧*
