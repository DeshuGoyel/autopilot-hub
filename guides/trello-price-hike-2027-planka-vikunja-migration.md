---
title: "Trello Price Hike 2027: Migrate to PLANKA or Vikunja"
description: "Trello paid plans rise 20% to 25% on Feb 1, 2027. Compare 2027 costs vs self-hosted PLANKA and Vikunja with Docker commands, Trello JSON import, and fixes."
tags: ["trello", "planka", "vikunja", "self-hosted"]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/trello-price-hike-2027-planka-vikunja-migration.md"
published: true
---

*Disclosure: This guide uses AI-assisted research verified against official vendor documentation as of January 2027. It contains one clearly labeled affiliate link for workflow automation (Make) and links to free LedgerNorth calculators.*

# Trello Price Hike 2027: Migrate to PLANKA or Vikunja

**TL;DR (Quick Answer):** Atlassian raises Trello Standard and Premium prices by 20% to 25% on your first renewal on or after February 1, 2027. Standard monthly jumps from $6.00 to $7.50 per user (+25%), and Premium annual rises from $10.00 to $12.00 per user. Self-hosted PLANKA and Vikunja eliminate per-seat billing entirely using Docker.

## What Changed in Trello Pricing for February 2027?

Atlassian announced across-the-board increases for Trello Standard and Premium subscriptions taking effect at each workspace's first renewal on or after February 1, 2027. Workspaces that buy or switch to annual billing by January 31, 2027 lock in the lower 2026 annual rates for one more billing year.

According to the official [Atlassian Support Trello Pricing Changes page](https://support.atlassian.com/trello/docs/trello-pricing-changes/) and [Trello Pricing](https://trello.com/pricing) (`Verified: January 2027`):

- **Trello Standard (Annual):** Rises from $5.00 to $6.00 per user/month ($60.00 to $72.00/user/year, **+20%**).
- **Trello Standard (Monthly):** Rises from $6.00 to $7.50 per user/month ($90.00/user/year, **+25%**).
- **Trello Premium (Annual):** Rises from $10.00 to $12.00 per user/month ($119.99 to $144.00/user/year, **+20%**).
- **Trello Premium (Monthly):** Rises from $12.50 to $15.00 per user/month ($180.00/user/year, **+20%**).
- **Trello Free (up to 10 collaborators per Workspace):** Unchanged at $0.
- **Trello Enterprise ($17.50/user/month annual headline rate):** Unchanged at this time.
- **Multi-board guests:** Billed at the same rate as full workspace members under Trello's billing rules.
- **Purchase-order Premium customers:** Excluded from this self-serve announcement; account teams handle renewals separately.

An annual plan renewed on November 1, 2026 keeps its old rate until November 1, 2027. Monthly plans see the higher bill starting in February 2027.

## How Does Trello 2027 Compare to PLANKA and Vikunja?

For a 25-seat team on Trello Standard, annual billing climbs from $1,500 to $1,800/year, while monthly billing hits $2,250/year. On Trello Premium, 25 seats reach $3,600/year (annual) or $4,500/year (monthly). Self-hosting PLANKA or Vikunja removes per-seat fees altogether, leaving only a single small VPS bill.

| Metric (`Verified: January 2027`) | Trello Standard (Feb 2027) | Trello Premium (Feb 2027) | PLANKA (Self-Hosted) | Vikunja (Self-Hosted) |
|---|---|---|---|---|
| Annual Price per Seat | $6.00/mo ($72/yr) | $12.00/mo ($144/yr) | $0 license (flat VPS cost) | $0 license (flat VPS cost) |
| Monthly Price per Seat | $7.50/mo ($90/yr) | $15.00/mo ($180/yr) | $0 license (flat VPS cost) | $0 license (flat VPS cost) |
| 25-Seat Annual Cost | $1,800/yr ($2,250 monthly) | $3,600/yr ($4,500 monthly) | Single VPS only | Single VPS only |
| Free Tier Limit | 10 collaborators / 10 boards | 10 collaborators / 10 boards | Unlimited self-hosted users | Unlimited self-hosted users |
| Multi-Board Guest Fee | Full paid seat rate | Full paid seat rate | Free | Free |
| Native Trello JSON Import | Native | Native | Yes (single-board JSON) | Supported via import tools |
| Deployment Method | Cloud-only (Atlassian) | Cloud-only (Atlassian) | Docker Compose (port 3000) | Docker / binary (port 3456) |
| Primary Docs Source | [Atlassian Support](https://support.atlassian.com/trello/docs/trello-pricing-changes/) | [Trello Pricing](https://trello.com/pricing) | [PLANKA Docs](https://docs.planka.cloud/docs/category/configuration/) | [Vikunja Docs](https://vikunja.io/docs/installing/) |

## How Do You Export Trello Boards and Deploy PLANKA or Vikunja?

Start by exporting each active Trello board as JSON (Board Menu > More > Print and export > Export as JSON). PLANKA supports direct single-board Trello JSON imports, while Vikunja deploys in one Docker command with SQLite persistence.

### Option A: Quick-Deploy Vikunja with Docker

Based on the official [Vikunja Installation Docs](https://vikunja.io/docs/installing/) and [Configuration Options](https://vikunja.io/docs/config-options/), create host directories with UID `1000` ownership and start the container on port `3456`:

```bash
mkdir -p $PWD/files $PWD/db
chown 1000 $PWD/files $PWD/db

docker run -d --name vikunja \
  --restart unless-stopped \
  -p 3456:3456 \
  -e VIKUNJA_SERVICE_PUBLICURL=https://tasks.example.com/ \
  -v $PWD/files:/app/vikunja/files \
  -v $PWD/db:/db \
  vikunja/vikunja

To harden a public instance, mount a config.yml read-only at /app/vikunja/config.yml:ro and disable open sign-ups with service.enableregistration: false and service.enablelinksharing: false. Note that Docker presets VIKUNJA_SERVICE_ROOTPATH=/app/vikunja/ and VIKUNJA_DATABASE_PATH=/db/vikunja.db, which take precedence over values in config.yml.
Option B: Run PLANKA and Import Trello Board JSON
Per the official PLANKA Configuration Docs and Admin User Guide, PLANKA runs via Docker Compose on port 3000 and reads BASE_URL from .env or docker-compose.yml:

# 1. Inspect logs after starting your PLANKA stack
docker compose logs -f planka

# 2. Verify reverse proxy BASE_URL matches your public HTTPS origin
# Example in docker-compose.yml environment:
# BASE_URL=https://kanban.example.com

Once your admin account is created (PLANKA v1.13+ no longer auto-creates a default admin user), open your project board menu and upload the exported Trello .json file directly.
Option C: Lock In 2026 Trello Annual Rates Before January 31, 2027
If you are not ready to migrate in January, switching from monthly to annual billing before January 31, 2027 preserves $60/user/year (Standard) or $119.99/user/year (Premium) until your next annual renewal in 2028. For a 25-seat Standard team, that saves $750 versus paying the new monthly rate across 2027.
What 3 Technical Edge Cases Break Trello Migrations?
Three issues commonly trip up teams switching from Trello to self-hosted Kanban tools: missing default admin accounts in PLANKA, broken permission mounts in Vikunja Docker volumes, and third-party Trello Power-Ups that do not export in standard JSON.

PLANKA v1.13+ Missing Default Admin User: Fresh PLANKA deployments no longer bootstrap a default admin login automatically (PLANKA Configuration Docs). Fix: Run PLANKA's admin-creation script from the folder containing docker-compose.yml right after starting the stack before exposing the app to your team.
Vikunja Volume Permission Errors & Env Precedence: Running Vikunja without setting ownership on $PWD/files and $PWD/db prevents SQLite writes. Also, environment variables (VIKUNJA_SERVICE_ROOTPATH, VIKUNJA_DATABASE_PATH) override config.yml. Fix: Run chown 1000 $PWD/files $PWD/db before docker run, and configure paths via environment variables rather than editing config.yml.
Power-Ups and Automation Rules Do Not Transfer: Trello explicitly prices Power-Ups separately, and Butler automation rules are excluded from plain JSON board exports. Fix: Audit active Power-Ups and webhook automations before canceling. Replace cross-app webhooks (for example Slack card alerts or email-to-board triggers) using an automation platform like Make (affiliate link) so workflows keep running cleanly after switching.
Should You Migrate Off Trello or Stay?
Stay on Trello if your workspace has 10 or fewer collaborators on the Free plan, or if you rely heavily on paid third-party Power-Ups and Atlassian Guard SSO. Migrate to PLANKA or Vikunja once paid seat and multi-board guest fees climb past $100/month.

Stay on Trello Free when: You have 10 or fewer collaborators and fit within 10 boards per Workspace ($0 cost, no February 2027 increase).
Renew Trello Annual before Jan 31, 2027 when: You want one more year at $60/user (Standard) or $119.99/user (Premium) while planning a gradual migration.
Migrate to PLANKA when: Your team wants a near-identical visual Kanban experience with native single-board Trello JSON imports and zero per-seat guest charges.
Migrate to Vikunja when: You prefer lightweight single-container Docker deployment, task lists alongside Kanban boards, and optional OIDC authentication.

For engineering teams evaluating issue trackers beyond Kanban boards, compare our Linear to Plane migration and pricing guide and our Notion to Obsidian migration guide. You can also model recurring team software costs using our free LedgerNorth Calculator Hub.
Frequently Asked Questions (FAQ)
Is Trello Free changing in February 2027?
No. Atlassian confirmed that Trello Free (up to 10 collaborators and 10 boards per Workspace) and Trello Enterprise are not changing at this time. Only Trello Standard and Premium plans increase on renewals on or after February 1, 2027.
How can existing Trello customers delay the 2027 price increase?
Switch monthly subscriptions to annual billing before January 31, 2027. Because the new prices apply only to renewals on or after February 1, 2027, an annual renewal in January locks in 2026 pricing until January 2028.
Does PLANKA charge per user or for multi-board guests?
No. Self-hosted PLANKA has no per-seat or guest license fee. Unlike Trello, which bills multi-board guests at full member rates, PLANKA lets you host unlimited internal members and external collaborators on your own server.
Can Vikunja disable public registration for private company teams?
Yes. Set service.enableregistration: false and service.enablelinksharing: false in your Vikunja configuration file (config.yml), or enable OIDC SSO via auth.openid.enabled: true so only authorized team accounts can access boards.
Primary Sources (Verified: January 2027)
Atlassian Support: Trello Pricing Changes
Trello Official Pricing Guide
PLANKA Documentation: Configuration & Trello Import
PLANKA Documentation: Admin User Setup
Vikunja Documentation: Installing with Docker
Vikunja Documentation: Configuration Options