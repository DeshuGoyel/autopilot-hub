---
title: "Create a new Starlight docs project"
description: "Mintlify Pro starts at $450/mo plus $0.01 AI credit overages. Compare real 2026 bills vs Astro Starlight and Fumadocs with migration commands."
tags:
  - devops
  - cloud
  - migration
  - engineering
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/mintlify-pricing-switch-fumadocs-starlight-2026.md"
published: true
---
title: "Mintlify Pricing 2026: Switch to Starlight or Fumadocs ($0)"description: "Mintlify Pro starts at $450/mo plus $0.01 AI credit overages. Compare real 2026 bills vs Astro Starlight and Fumadocs with migration commands."tags: [mintlify, starlight, fumadocs, docs]canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/mintlify-pricing-switch-fumadocs-starlight-2026.md"published: true
Disclosure: This migration guide was compiled with AI-assisted research and primary-source pricing checks as of December 2026. It contains an affiliate link to Make for automating GitHub pull-request and docs-release alerts. If you sign up through that link, we may earn a commission at no extra cost to you.
Mintlify Pricing 2026: How to Switch to Astro Starlight or Fumadocs
Quick Answer (TL;DR): Mintlify Pro costs $450/month billed annually ($540/month monthly) with 10,000 shared AI credits, then charges $0.01 per extra credit. Because each AI Assistant answer burns 25 credits, a busy docs site averaging 500 questions/day hits roughly $4,000/month. Teams wanting predictable $0 hosting can migrate MDX docs to Astro Starlight (with Pagefind search) or Fumadocs on Cloudflare Workers Static Assets.
What Changed in Mintlify Pricing in 2026?
Since September 8, 2026, Mintlify switched from token-based metering to fixed per-action credit prices across AI Assistant answers and Autopilot updates, while removing per-editor seat fees on Pro and Enterprise plans. Automations moved to Enterprise-only, leaving Pro teams reliant on credit-metered Autopilot runs.

Verified: December 28, 2026 against Mintlify Pricing, Mintlify Credit Docs, and Documentation.AI.

Key structural changes to watch before renewing:

Fixed Per-Action Credits: Each answered AI Assistant question costs 25 credits (0 if it cannot answer). Each autonomous Autopilot pull request update costs 250 credits (0 if nothing needs changing or if you request it directly).
Unmetered Writing Agent & Seats: Editor seats are now unlimited on Pro and Enterprise (5 on Free, 10 on Starter), and the editor/Slack writing agent consumes 0 credits.
Overages & Spend Controls: Overages default to OFF (AI features pause when credits run out). Turning overages on bills $0.01 per credit unless you configure a site spend cap or buy monthly add-on packs (15,000 credits for $145, 40,000 for $370, or 90,000 for $800). Up to 50% of unused credits roll over.
Starter Tier Visibility: Some signups see Starter at $150/month annual ($180/month monthly) with 10 editors and 5,000 credits, while other views display only Free, Pro, and Enterprise, as noted by Ferndesk.

If you are auditing other SaaS seat and usage-based cliffs this quarter, check our guides on Linear usage-based pricing 2026 vs Plane and Vercel pricing cliff vs Cloudflare Workers & Coolify.
How Do Mintlify, Astro Starlight, and Fumadocs Compare in 2026?
Self-hosted Astro Starlight and Fumadocs both cost $0 in licensing and can serve static documentation for free on Cloudflare Workers Static Assets, whereas Mintlify charges $150/month (Starter) or $450/month (Pro) annually before AI overages. Managed alternatives like DocsAlot ($79/month) and Ferndesk Pro ($149/month) sit in between.

Verified: December 2026 across Mintlify Pricing, Cloudsteading, DocsAlot, and Ferndesk.

Feature / Cost
Mintlify (Pro)
Astro Starlight (OSS)
Fumadocs (OSS)
Ferndesk / DocsAlot (Managed)
Base Monthly Price
$450/mo annual ($540/mo monthly)
$0 (MIT open source)
$0 (MIT open source)
Ferndesk Pro: $149/mo ($1,490/yr); DocsAlot Startup: $79/mo
Editor Seats
Unlimited (5 on Free, 10 on Starter)
Unlimited (Git-based)
Unlimited (Git-based)
Unlimited on Ferndesk & DocsAlot
Built-in Search
Included
Pagefind static search (free, zero config)
Built-in Orama/custom search
Included
AI Assistant / Credits
10,000 credits/mo (25/answer, $0.01 overage)
BYO API / optional RAG widget
Built-in Markdown/LLM exports + BYO AI
Unlimited AI article drafting (Ferndesk)
API Playground / OpenAPI
Included (Free and up)
Via Starlight OpenAPI plugin
Native OpenAPI support
Focus on help center / docs-as-code
Hosting & Maintenance
Fully managed by Mintlify
Self-hosted (free static assets on Cloudflare)
Self-hosted (Next.js / React runtime)
Fully managed

Real-World Mintlify Pro Monthly Cost Scenarios (Annual Billing):

Per Documentation.AI (checked December 28, 2026):

Internal Docs (light AI, ~4,500 credits/mo): $450/month ($5,400/year).
Public Docs (~1,000 Assistant Qs/mo + 8 Autopilot PRs = 27,000 credits): Base $450 + 15,000 add-on ($145) + 2,000 overage ($20) = ~$615/month ($7,380/year).
Busy Developer Site (~500 Assistant Qs/day = 375,000 credits): Base $450 + largest 90,000 add-on ($800) + 275,000 overage ($2,750) = ~$4,000/month on self-serve pricing.
How Do You Migrate from Mintlify to Astro Starlight on Cloudflare?
You can migrate Markdown and MDX content from Mintlify into Astro Starlight in under an hour by scaffolding a new Starlight project, copying your docs directory into src/content/docs/, stripping Mintlify-specific JSX components, and deploying the static build to Cloudflare Workers Static Assets for $0 bandwidth on direct static requests.
Step 1: Scaffold a New Astro Starlight Project
Run these commands locally inside a new folder alongside your existing Mintlify repo:

# Create a new Starlight docs project
npm create astro@latest my-docs -- --template starlight

# Move into the project and install dependencies
cd my-docs && npm install
Step 2: Copy Markdown Files and Configure Navigation
Copy your existing Mintlify .mdx files into src/content/docs/, then register your sidebar inside astro.config.mjs:

import { defineConfig } from 'astro/config';
import starlight from '@astrojs/starlight';

export default defineConfig({
  site: 'https://docs.yourdomain.com',
  integrations: [
    starlight({
      title: 'Your Product Docs',
      social: [{ icon: 'github', label: 'GitHub', href: 'https://github.com/org/repo' }],
      sidebar: [
        { label: 'Getting Started', autogenerate: { directory: 'guides' } },
        { label: 'API Reference', autogenerate: { directory: 'reference' } },
      ],
    }),
  ],
});
Step 3: Build and Deploy Static Assets to Cloudflare Workers
Verify Pagefind search indexes cleanly on build, then deploy directly as static assets (no paid Worker invocations for static HTML/CSS/JS):h
Build static output and generate Pagefind search index
npm run build
Deploy static dist/ folder via Wrangler
npx wrangler deploy --assets=./dist --compatibility-date=2026-12-01


If you prefer **React/Next.js** and native OpenAPI components over Astro, scaffold **Fumadocs** instead with `npx create-fumadocs-app` and deploy to Cloudflare or your existing VPS.

## What Are the 3 Biggest Technical Edge Cases When Leaving Mintlify?

Moving off Mintlify is rarely a raw copy-paste because Mintlify bundles custom MDX components, an automatic MCP server, and OpenAPI playground config inside `docs.json` / `mint.json`. Account for these three edge cases before switching DNS.

### Edge Case 1: Custom Mintlify MDX Components Break Astro Builds

Mintlify components such as `<CardGroup>`, `<AccordionGroup>`, `<Steps>`, `<Tip>`, and `<CodeGroup>` are not native Markdown and will throw compile errors in Starlight or Fumadocs.
* **Fix:** Run a quick search-and-replace script to map Mintlify tags to Starlight built-ins (`<CardGrid>`, `<Steps>`, `<Aside type="tip">`, and `<Tabs>`) or Fumadocs equivalents before running `npm run build`.

### Edge Case 2: Loss of Automatic Hosted MCP Server and Autopilot PRs

Mintlify includes a hosted MCP server on every plan and Autopilot PR generation on Starter/Pro. Static Starlight builds do not run a background Git-watching agent.
* **Fix:** Generate a static `/llms.txt` file at build time for AI crawlers, and trigger release-note reminders or Slack-to-GitHub doc-update issues using [Make](https://www.make.com/en/register?pc=autopilothub) instead of paying 250 Mintlify credits per automated PR.

### Edge Case 3: Broken URL Paths and SEO Redirects

Mintlify automatically strips `/docs` prefixes or file extensions based on navigation config, which can shift URLs when moving into `src/content/docs/`.
* **Fix:** Diff every URL in your live Mintlify `/sitemap.xml` against your new `dist/sitemap-index.xml` and add explicit 301 rules inside Cloudflare `_redirects` before cutover. Also model your build-vs-buy breakeven using our free tools on the [LedgerNorth Calculator Hub](https://deshugoyel.github.io/autopilot-hub/).

## Should You Stay on Mintlify or Migrate to Starlight / Fumadocs?

Choose based on your AI Assistant query volume, engineering appetite for maintaining builds, and whether non-technical writers need a browser-based web editor.

| Team Profile | Recommended Path | Why It Fits |
| --- | --- | --- |
| Solo dev or small OSS project (<=5 editors, no AI assistant) | Stay on Mintlify Free ($0/mo) | Includes hosting, custom domain, Git sync, MCP server, and API playground |
| Public docs with high reader AI query volume (>5,000 Qs/mo) | Migrate to Astro Starlight ($0) + BYO RAG API | Eliminates $0.01/credit overage cliffs that can push Mintlify past $4,000/mo |
| React/Next.js engineering team wanting custom interactive UI | Migrate to Fumadocs ($0) | Native OpenAPI, React component freedom, and LLM-friendly Markdown outputs |
| Non-technical support team needing zero-Git editing | Ferndesk Pro ($149/mo) or DocsAlot ($79/mo) | Managed editor without Mintlify's $450/mo Pro floor |
| Series B+ API platform with strict SSO/SCIM & SLA needs | Stay on Mintlify Pro/Enterprise (with spend caps) | Keeps managed infra, Automations, and zero maintenance overhead |

## Frequently Asked Questions (FAQ)

### How much does a Mintlify AI Assistant answer cost in 2026?

Since September 8, 2026, each answered question in Mintlify's AI Assistant costs a flat 25 credits (questions it cannot answer cost 0 credits). Beyond your plan's included credit pool, overages bill at $0.01 per credit, which equals $0.25 per answered question.

### Is Astro Starlight free to host with full-text search?

Yes. Astro Starlight is MIT-licensed open source and ships with Pagefind static full-text search enabled by default with zero external API keys. Hosting the static output on Cloudflare Workers Static Assets keeps direct static asset requests free and unlimited.

### Can I move Mintlify MDX files directly into Starlight unchanged?

No. Standard Markdown syntax transfers cleanly, but Mintlify-specific JSX components like CardGroup, CodeGroup, and Accordion must be remapped to Starlight or Fumadocs components, and navigation metadata must be moved into Astro's config.

### Does Mintlify roll over unused monthly AI credits?

Yes, partially. Mintlify allows up to 50% of unused monthly AI credits to roll over to the next billing cycle, capping your total available balance at 1.5 times your organization's monthly credit allocation.