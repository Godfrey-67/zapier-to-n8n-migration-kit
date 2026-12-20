# zapier-to-n8n-migration-kit

Production-ready reference kit for migrating a high-volume 8-step Zapier client-intake workflow onto self-hosted **n8n** with automatic HTTPS, PostgreSQL 16, execution pruning, and global error alerting.

Zero fluff. Clone, configure `.env`, deploy on a VPS, import both workflows, bind credentials, go live.

---

## Architecture

```mermaid
flowchart LR
    Client["Webhook Caller (Form / CRM)"] -->|HTTPS + X-Webhook-Secret| Caddy["Caddy 2 (Auto TLS)"]
    Caddy -->|HTTP :5678| N8N["n8n (Self-Hosted)"]
    N8N <--> PG["PostgreSQL 16"]

    subgraph LeadRouter["workflows/agency-lead-router.json"]
        W["Webhook Trigger"] --> V["Validate Required Fields"]
        V -->|Valid| N["Normalize & Deduplicate"]
        V -->|Missing| R400["Respond 400"]
        N --> S{"Route by Lead Tier"}
        S -->|High-Value| GH["Upsert Lead (Sheets)"]
        GH --> SL["Notify Team (Slack)"]
        SL --> R200["Respond 200"]
        S -->|Standard| GS["Upsert Lead (Sheets)"]
        GS --> R200
        S -->|Invalid / Unmatched| R400
        GH -.->|Retry x3 then Error| R502["Respond 502"]
        GS -.->|Retry x3 then Error| R502
        SL -.->|Retry x3 then Error| R502
    end

    N8N -.->|Unhandled Failure| Err["workflows/global-error-alerter.json"]
    Err --> TG["Telegram Alert"]
    TG -.->|Fallback| SLF["Slack Alert"]
```

---

## Zapier Team vs. Self-Hosted n8n Cost Comparison

December 2026 Zapier Team **monthly billing rates** vs. a standard Linux VPS running this Docker stack:

| Monthly Task Volume | Zapier Team (Monthly) | Self-Hosted n8n (VPS) | Annual Savings |
| :--- | :---: | :---: | :---: |
| **2,000 tasks/mo** | $103.50/mo | ~$6/mo | ~$1,170/yr |
| **5,000 tasks/mo** | $178.50/mo | ~$6/mo | ~$2,070/yr |
| **10,000 tasks/mo** | $253.50/mo | ~$10/mo | ~$2,922/yr |
| **50,000 tasks/mo** | $598.50/mo | ~$15/mo | ~$7,002/yr |

- **Task multiplication:** Zapier bills **every action step**. Running a 5-step Zap 2,000 times consumes **10,000 tasks/mo** ($253.50/mo on Zapier Team). An 8-step Zap at the same run volume consumes **16,000 tasks/mo**.
- **Overage penalty:** Zapier charges **2.5x** per-task overage rates on monthly plans once you cross your tier cap.
- **Self-hosted n8n:** Zero per-task or per-step metering. Execution cost is bounded by VPS CPU/RAM, not action count.

*(VPS figures reflect typical 1–4 vCPU Hetzner / DigitalOcean / Vultr monthly rates excluding optional backups or managed DB add-ons.)*

---

## Repository Contents

```text
.
├── docker-compose.yml              # n8n + Postgres 16 + Caddy 2 with healthchecks & pruning
├── Caddyfile                       # Automatic Let's Encrypt HTTPS + security headers
├── .env.example                    # Environment variable template (never commit real .env)
└── workflows/
    ├── agency-lead-router.json     # 8-step Zapier client-intake replacement
    └── global-error-alerter.json   # Instance-wide Error Trigger -> Telegram (+ Slack fallback)
```

### Hardening Defaults Included

- **Database:** `postgres:16-alpine` on an isolated internal Docker bridge network (`n8n-internal`) with persistent named volume `postgres_data` and `pg_isready` healthcheck.
- **Automatic TLS:** `caddy:2-alpine` provisions and renews Let's Encrypt certificates with HSTS, `nosniff`, `SAMEORIGIN`, stripped `Server` header, and a 16 MB request body cap.
- **Execution pruning:** `EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE=168` (7 days), `EXECUTIONS_DATA_PRUNE_MAX_COUNT=50000`, `EXECUTIONS_DATA_SAVE_ON_PROGRESS=false`.
- **Retries & error paths:** External calls in both workflows use `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 5000`, with explicit `400` / `502` webhook responses and `onError: continueErrorOutput`.
- **Encryption key:** Explicit `N8N_ENCRYPTION_KEY` placeholder in `.env.example` so credentials stay portable across rebuilds.

---

## 5-Step VPS Deployment Guide

### 1. Provision a VPS & add a 2 GB swap file (small 1–2 GB RAM servers)

Point an `A` record for your subdomain (e.g., `n8n.example.com`) at the VPS IP, open ports `80` and `443`, then SSH in and create a 2 GB swap file so n8n never hits the OOM killer during bursts or upgrades:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 2. Install Docker & Docker Compose

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker "$USER"
newgrp docker
```

### 3. Clone this repo & configure `.env`

```bash
git clone https://github.com/Godfrey-67/zapier-to-n8n-migration-kit.git
cd zapier-to-n8n-migration-kit
cp .env.example .env
```

Generate a permanent encryption key and a strong Postgres password, then fill them into `.env` alongside `N8N_DOMAIN` and `CADDY_EMAIL`:

```bash
openssl rand -hex 32   # paste into N8N_ENCRYPTION_KEY
openssl rand -base64 24 # paste into POSTGRES_PASSWORD
nano .env
```

> Back up `N8N_ENCRYPTION_KEY` offline. Losing or changing it invalidates every stored credential in Postgres.

### 4. Start the stack

```bash
docker compose up -d
docker compose ps
```

Wait until `postgres`, `n8n`, and `caddy` all report `healthy`, then open `https://<your-N8N_DOMAIN>` and create your owner account.

### 5. Import both workflows & bind credentials

1. In n8n, import `workflows/global-error-alerter.json`:
   - Bind your **Telegram Bot API** credential and replace `YOUR_CHAT_ID`.
   - Bind your **Slack API** credential (fallback) and replace `YOUR_CHAT_ID`.
   - Activate **Global Error Alerter**.
2. Import `workflows/agency-lead-router.json`:
   - Create a **Header Auth** credential (`Name: X-Webhook-Secret`, `Value: <your secret>`) and assign it to **Webhook Trigger**.
   - Bind **Google Sheets OAuth2** and replace `YOUR_GOOGLE_SHEET_ID` (sheet tab: `Leads`, matching column: `email`).
   - Bind **Slack API** and replace `YOUR_CHAT_ID` for High-Value lead alerts.
   - Open **Workflow Settings → Error Workflow** and select **Global Error Alerter**.
   - Activate the workflow.

#### Quick smoke test

```bash
curl -i -X POST https://n8n.example.com/webhook/agency-lead-intake \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: YOUR_WEBHOOK_SECRET" \
  -d '{
    "name": "Alex Rivera",
    "email": "alex@acme-corp.example",
    "company": "Acme Corp",
    "phone": "(555) 234-5678",
    "monthly_budget": 8000,
    "company_size": 40,
    "urgency": "immediate",
    "source": "landing-page"
  }'
```

Expected response: `HTTP/2 200` with `{"status":"accepted","lead_tier":"high_value","email":"alex@acme-corp.example"}`.

---

## Security & Operations Notes

- Update `n8n` cleanly with: `docker compose pull && docker compose up -d`.
- Back up Postgres on a schedule:
  `docker exec n8n-postgres pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB" | gzip > n8n-backup-$(date +%F).sql.gz`
- Never commit `.env` (already excluded via `.gitignore`).

---

Migrating agency workflows off Zapier or Make, or offloading technical n8n builds?
Reach out via [Email](mailto:your-email@example.com) · [LinkedIn](https://linkedin.com/in/your-handle) · [X](https://x.com/your-handle).
