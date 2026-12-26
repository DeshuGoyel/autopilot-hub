---
title: "Airtable to Baserow Migration: 2026 Pricing & Docker Guide"
description: "Escape Airtable's 1,000-row free cap and $20 to $45/seat pricing. Compare verified 2026 Baserow plans and migrate via Docker Compose step by step."
tags: ["airtable", "baserow", "selfhosted", "migration"]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/airtable-to-baserow-migration-2026.md"
published: true
---

*Disclosure: This technical migration guide uses AI-assisted research verified against official vendor documentation as of December 2026. It contains zero affiliate links and zero sponsored placements.*

## Quick Answer: How Much Do You Save Moving From Airtable to Baserow?

**TL;DR:** Airtable Team costs $20/user/month billed annually ($24 monthly) for 50,000 records per base, and Business costs $45/user/month ($54 monthly) for 125,000 records. Baserow Cloud Premium cuts seat cost in half at $10/user/month annually ($12 monthly) for 50,000 rows, while self-hosted Baserow 3.0.2 removes per-seat database fees entirely on Docker.

## How Does Airtable Pricing Compare to Baserow in 2026?

Baserow beats Airtable on both entry capacity and per-seat scaling. Airtable Free caps every base at 1,000 cumulative records and 1,000 monthly API calls, whereas Baserow Cloud Free includes 3,000 rows and 2 GB storage. At 10 editors, Airtable Team costs $2,400/year versus $1,200/year on Baserow Premium.

All figures below are pulled directly from the official [Airtable Plans Overview](https://support.airtable.com/articles/2277136852-airtable-plans-overview) (updated October 19, 2026), [Airtable Pricing page](https://airtable.com/pricing), and [Baserow Pricing page](https://baserow.io/pricing). *Verified: December 2026.*

| Feature / Limit | Airtable Free | Airtable Team | Airtable Business | Baserow Cloud Free | Baserow Cloud Premium | Baserow Cloud Advanced |
|---|---|---|---|---|---|---|
| Price (Annual Billing) | $0/mo | $20/user/mo ($24 mo-to-mo) | $45/user/mo ($54 mo-to-mo) | $0/mo | $10/user/mo ($12 mo-to-mo) | $18/user/mo ($22 mo-to-mo) |
| Row / Record Cap | 1,000 per base | 50,000 per base | 125,000 per base | 3,000 per workspace | 50,000 per workspace | 250,000 per workspace |
| Storage Cap | 1 GB per base | 20 GB per base | 100 GB per base | 2 GB per workspace | 20 GB per workspace | 100 GB per workspace |
| API / Usage Allowance | 1,000 calls/workspace/mo | 100,000 calls/workspace/mo | Unlimited monthly calls | 2,000 usage credits/mo | 100,000 usage credits/mo | 500,000 usage credits/mo |
| Automation Runs | 100 runs/mo | 25,000 runs/mo | 100,000 runs/mo | Core triggers & actions | Core + AI nodes | Core + AI nodes |
| Revision History | 2 weeks | 1 year | 1 year | 14 days | 90 days | 180 days |
| Editors / Seats | Max 5 editors | Per billable editor | Per billable editor | Unlimited workspace | Per seat | Per seat |

For a quick 10-editor cost calculation (annual billing, before tax):

- **Airtable Team (10 editors):** `10 x $20 x 12 = $2,400/year` (capped at 50,000 records per base).
- **Airtable Business (10 editors):** `10 x $45 x 12 = $5,400/year` (needed once a single base passes 50,000 records).
- **Baserow Cloud Premium (10 editors):** `10 x $10 x 12 = $1,200/year` (50% lower than Airtable Team).
- **Baserow Self-Hosted (`baserow/baserow:3.0.2`):** Open-source core at $0 license cost; you pay only for your VPS, PostgreSQL backups, and S3-compatible media storage.

Note one critical billing mismatch in Airtable's own documentation: the [Airtable Pricing FAQ](https://airtable.com/pricing) states Team and Business bill users with **edit permissions**, while the [Airtable Plans Overview](https://support.airtable.com/articles/2277136852-airtable-plans-overview) lists **Commenter or higher** as billable on Team. Audit active seat roles before your next renewal cycle.

If you are cutting other recurring SaaS or infrastructure bills alongside Airtable, check our verified guides on [Deno Deploy shutdown migration to Cloudflare Workers](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/deno-deploy-shutdown-migrate-cloudflare-workers-2027.md) and [Netlify 300-credit caps and Render 30-day Postgres expiry](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/netlify-render-free-tier-traps-dec2026.md).

## How Do You Migrate From Airtable to Self-Hosted Baserow Step by Step?

You can migrate an Airtable workspace to self-hosted Baserow in under 30 minutes using Baserow's official all-in-one Docker image (`baserow/baserow:3.0.2`). Deploy Baserow with persistent volumes and a localhost-bound firewall port, export your Airtable schema and tables, import records, and reconnect formulas and linked fields cleanly.

### Step 1: Prepare the Host and Secrets

According to the official [Baserow Docker Compose documentation](https://baserow.io/docs/installation/install-with-docker-compose) and [Baserow Docker docs](https://baserow.io/docs/installation/install-with-docker), Docker 19.03+ is the minimum runtime requirement, with 4 GB RAM recommended for comfortable production operation. *Verified: December 2026.*

```bash
mkdir -p ~/baserow-prod && cd ~/baserow-prod
cat << 'EOF' > .env
BASEROW_PUBLIC_URL=https://db.yourdomain.com
HOST_PUBLISH_IP=127.0.0.1
SECRET_KEY=replace-with-random-64-char-secret
DATABASE_PASSWORD=replace-with-strong-db-password
REDIS_PASSWORD=replace-with-strong-redis-password
EOF
Step 2: Create docker-compose.yml for Baserow 3.0.2
Bind the container port to 127.0.0.1 so your reverse proxy (Caddy or Nginx) handles TLS while preventing Docker from bypassing host firewall rules.

services:
  baserow:
    container_name: baserow
    image: baserow/baserow:3.0.2
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "${HOST_PUBLISH_IP:-127.0.0.1}:8080:80"
    volumes:
      - baserow_data:/baserow/data
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:80/api/_health/ || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 5

volumes:
  baserow_data:
Step 3: Start Baserow and Verify Health
Launch the container detached and confirm the API health endpoint responds before importing data.

docker compose up -d
docker compose ps
curl -sf http://127.0.0.1:8080/api/_health/
Step 4: Import Airtable Bases and Reconnect Links
Open your Baserow dashboard, create your first admin account, and use the built-in Airtable importer (for public shared base links) or upload exported CSVs table by table. For attachments larger than 1 GB, route binary files to S3-compatible object storage instead of local container disk.

Keep Airtable read-only for 14 days after cutover so team members can verify rollups, lookup columns, and filtered views before downgrading to Free.
Which 3 Technical Edge Cases Break Most Airtable-to-Baserow Migrations?
Most failed migrations occur during data transfer and production hardening rather than UI setup: CSV exports flatten linked records and attachment binaries, Docker's default port binding silently bypasses Linux UFW firewalls, and Airtable's fixed 5 requests/second API cap throttles bulk export scripts.
1. CSV Exports Flatten Linked Records, Formulas, and Attachments
Exporting Airtable views as CSV preserves plain text values but breaks foreign-key relationships, rollup formulas, and expiring attachment URLs. Recreate lookup/link columns after importing parent tables first, or run an API-based migration script that preserves row IDs while downloading attachment files to durable object storage before Airtable URLs expire.
2. Docker Port Exposure Bypasses UFW Firewalls
The official Baserow Docker Compose docs explicitly warn that binding containers to 0.0.0.0 bypasses Linux UFW firewall rules and exposes Baserow directly to the public internet. Always set HOST_PUBLISH_IP=127.0.0.1 (as shown in the Compose file above) and terminate HTTPS strictly through Nginx or Caddy with proper BASEROW_PUBLIC_URL configuration.
3. Airtable's Fixed 5 req/sec API Rate Limit Throttles Bulk Scripts
Even on Business or Enterprise Scale plans, Airtable enforces a 5 requests per second per base rate limit across all API calls, returning HTTP 429 with a 30-second cooldown when exceeded. Batch record reads/writes carefully (with exponential backoff) during automated exports, and avoid running live two-way sync scripts in parallel with bulk migration jobs.
When Should You Migrate to Baserow vs Stay on Airtable?
Migrate to Baserow when growing editor counts, 50,000-row base caps, or data-residency requirements inflate your Airtable invoice past budget. Stay on Airtable if non-technical teams rely heavily on Airtable's native third-party marketplace extensions, Portals, or Enterprise governance and have no owner for Docker maintenance.

Team & Operational Profile
Recommended Path
Why
5 to 20+ editors hitting Team ($20/seat) bill shock
Baserow Cloud Premium ($10/seat)
Cuts annual seat spend by 50% with identical 50K-row base headroom
Technical team needing unlimited rows & data ownership
Self-Hosted Baserow 3.0.2 (Docker)
$0 software license; PostgreSQL backend with full local control
Ops team heavily dependent on Airtable Portals/Extensions
Stay on Airtable Team/Business
Zero retraining friction; native enterprise integrations
Small hobby base (<1,000 rows, <5 editors)
Airtable Free or Baserow Free
Both cost $0; Baserow gives 3x more free rows (3,000 vs 1,000)
Frequently Asked Questions (FAQ)
Is Baserow free for self-hosting in 2026?
Yes. Baserow's open-source core (baserow/baserow:3.0.2) is free to self-host on Docker with no per-seat fee. You pay only for your VPS compute, backups, and storage. Advanced features such as row comments, Kanban/timeline views, SSO, and audit logs require a paid self-hosted license.
Does Airtable delete your data if you exceed 1,000 records on Free?
No. Airtable never deletes your records when you pass plan limits. You retain read access, filtering, and CSV export, but Airtable blocks adding new records or attachments (including through forms and API calls) until you delete rows or upgrade to Team.
How much storage does Baserow Cloud Free include compared to Airtable Free?
Baserow Cloud Free includes 3,000 rows and 2 GB of storage per workspace, plus 2,000 monthly usage credits and an MCP server with 75+ tools. Airtable Free allows 1,000 records and 1 GB of attachment storage per base, plus 1,000 monthly API calls.
Should I use Baserow's all-in-one Docker image or standalone containers?
Start with the all-in-one baserow/baserow:3.0.2 image for small to medium teams because PostgreSQL, Redis, backend, and frontend run inside a single managed container. Move to standalone baserow/backend and baserow/web-frontend images only when you need horizontal Kubernetes scaling.
Next Step: Model Your Team & Infrastructure Budget
Planning SaaS consolidations alongside contractor payroll or operating runway? Explore our free, no-signup utility calculators at the LedgerNorth Calculator Hub to model recurring costs accurately.