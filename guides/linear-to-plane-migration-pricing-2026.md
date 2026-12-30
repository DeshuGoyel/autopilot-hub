---
title: "Install Docker if not already present"
description: "Linear moved Code Intelligence to usage-based billing in Dec 2026. Compare Linear vs Plane and Jira pricing with self-hosted Docker Compose steps."
tags:
  - devops
  - cloud
  - migration
  - engineering
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/linear-to-plane-migration-pricing-2026.md"
published: true
---
title: "Linear Usage-Based Pricing 2026: Switch to Plane (Docker)"
description: "Linear moved Code Intelligence to usage-based billing in Dec 2026. Compare Linear vs Plane and Jira pricing with self-hosted Docker Compose steps."
tags: [linear, plane, docker, devops]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/linear-to-plane-migration-pricing-2026.md"
published: true

Disclosure: This migration guide was compiled with AI-assisted research and primary-source pricing verification as of December 2026. It contains an affiliate link to Make for automating issue webhooks between Linear, Plane, and Slack. If you sign up through that link, we may earn a commission at no extra cost to you.
Linear Usage-Based Pricing 2026: How to Switch to Plane on Docker
Quick Answer (TL;DR): Between December 21 and December 28, 2026, Linear moved Code Intelligence from Included to usage-based billing on Business ($16/user/month annual) and Enterprise plans. Engineering teams facing unpredictable metered costs can switch to Plane Pro ($6/seat/month annual, 40% cheaper than Linear Basic) or self-host Plane Community Edition (AGPL v3, $0) using Docker Compose on a 4-CPU, 8 GB RAM server.
What Changed in Linear Pricing in December 2026?
Linear shifted Code Intelligence from an included plan feature to usage-based pricing on both Business and Enterprise tiers between December 21 and December 28, 2026 UTC, as tracked by PricingSaaS. Combined with Linear's existing metered features, engineering teams now face variable monthly spend on top of base seat licenses.

On the official Linear pricing page (Verified: December 2026), several AI and automation capabilities already bill on a usage basis:

Code Intelligence: Shifted from Included to Usage-based on Business and Enterprise plans (December 2026).
Cloud Coding Agent, BYOK, Review Agent (Beta), and Automations: Billed on a usage-based model rather than a flat seat fee.
Guest Accounts: Linear bills guest accounts as paid members on Business plans, increasing seat count for external contractors and clients.
Cloud-Only Architecture: Linear hosts data exclusively in US or EU cloud regions and offers no self-hosted deployment option.

If your team also plans around upcoming developer tool renewals, see our breakdown of the JetBrains 2027 price hike and alternatives and our guide on cutting observability bills in Sentry to GlitchTip migration 2026.
How Do Linear, Plane, and Jira Pricing Compare in 2026?
Plane Pro costs $6 per seat per month billed annually, which is 40% less than Linear Basic ($10/user/month annual), while Plane Business ($13/seat/month annual) is roughly 19% cheaper than Linear Business ($16/user/month annual). Self-hosted Plane Community Edition is $0 under AGPL v3 with unlimited users.

Verified: December 2026 across Linear Pricing, Plane Pricing, t0ggles Comparison, and GetPricePulse.

Feature / Tier
Linear (Cloud-Only)
Plane (Cloud or Self-Hosted)
Jira + Confluence Benchmark
Free Tier
Unlimited members, 250 issues, 2 teams, 10 MB upload
Cloud Free: $0 up to 12 users (no integrations); Self-Hosted CE: $0 unlimited users (AGPL v3)
Limited free cloud tier
Entry Paid Plan
Basic: $10/user/mo annual ($12/mo monthly), 5 teams
Pro: $6/seat/mo annual ($8/mo monthly), GitHub 2-way sync, Wiki, Dashboards
10-user annual benchmark: Jira Standard $950/yr + Confluence Standard $720/yr
Mid-Tier Plan
Business: $16/user/mo annual ($18/mo monthly), 15 release pipelines, SLAs, Triage
Business: $13/seat/mo annual ($15/mo monthly), approvals, project templates
Scales above Plane Pro/Business for combined wiki + issue tracking
AI Billing Model
Usage-based (Code Intelligence, Cloud Coding Agent, Review Agent Beta, Automations)
Pro: 500 AI credits/seat/mo; Business: 1,000 AI credits/seat/mo (no rollover)
Varies by add-on tier
Guest Accounts
Billed as full members on Business
5 free Guests per paid seat on Pro and Business
Standard licensing rules apply
Self-Hosting
Not supported (US/EU cloud only)
Docker Compose, Kubernetes (1.8.3+), Docker Swarm, AWS Marketplace
Data Center / Cloud Connect EOL Jan 31, 2027

Verified Annual Cost Examples (December 2026):

10-User Team: Plane Pro costs $720/year versus $1,670/year for Jira Standard ($950/year) plus Confluence Standard ($720/year), saving $950/year (57%), per Plane pricing.
25-User Team: Switching from Linear Basic ($10/user/month annual) to Plane Pro ($6/seat/month annual) saves $1,200/year in base seat costs alone before counting guest licenses or usage-based AI overages, per t0ggles.

Note for Atlassian teams evaluating this window: Atlassian confirmed end of support for Atlassian Connect on January 31, 2027 for Commercial and Isolated Cloud (February 28, 2027 for Gov Cloud) on the Atlassian Connect retirement blog.
How Do You Self-Host Plane with Docker Compose?
You can self-host Plane Community Edition using the official Prime CLI Docker Compose installer on a single Linux server with at least 4 CPU cores, 8 GB RAM, and 50 GB of storage, as documented on Plane Self-Hosted. The base container image stays under 2 GB.
Step 1: Provision Hardware and Check Requirements
Ensure your VPS or bare-metal server meets these minimums before running the installer:

CPU: 4 cores minimum
Memory: 8 GB RAM minimum
Disk: 50 GB available storage
Runtime: Docker and Docker Compose v2 installed
Step 2: Install Plane via Prime CLI (Express Docker Setup)
Run the following official installation commands on your Linux host (Ubuntu/Debian):

# Install Docker if not already present
curl -fsSL https://get.docker.com | sh

# Create a dedicated directory for Plane self-hosted deployment
mkdir -p /opt/plane-selfhost && cd /opt/plane-selfhost

# Run the official Plane Prime CLI setup script
curl -fsSL https://prime.plane.so/install/ | sh -

During setup, choose Express for a single-host Docker Compose deployment or Advanced if you plan to attach external PostgreSQL, Redis, or S3-compatible object storage.
Step 3: Verify .env Security and Start Services
Open the generated plane.env file in /opt/plane-selfhost/plane-app/plane.env and verify the core variables before exposing the instance behind Caddy, Nginx, or Cloudflare Tunnel:

DOMAIN_NAME=plane.yourdomain.com
WEB_URL=https://plane.yourdomain.com
SECRET_KEY=replace-with-a-64-char-random-string
CORS_ALLOWED_ORIGINS=https://plane.yourdomain.com
USE_MINIO=1

Once verified, start or inspect the stack with Docker Compose:h
Start all Plane services in detached mode
docker compose -f /opt/plane-selfhost/plane-app/docker-compose.yaml up -d
Check container health and startup logs
docker compos