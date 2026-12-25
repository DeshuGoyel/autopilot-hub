---
title: "Deno Deploy Shutdown: Migrate to Cloudflare Workers (2027)"
description: "Deno Deploy shuts down in April 2027. Compare verified 2026 pricing, replace Deno KV, and migrate production apps to Cloudflare Workers step by step."
tags: ["cloudflare", "deno", "migration", "serverless"]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/deno-deploy-shutdown-migrate-cloudflare-workers-2027.md"
published: true
---

*Disclosure: This technical migration guide uses AI-assisted research verified against official vendor documentation as of December 2026. It contains zero affiliate links and zero sponsored placements.*

## Quick Answer: How Do You Migrate Off Deno Deploy Before April 2027?

**TL;DR:** Deno Deploy shuts down in April 2027, six months after the October 9, 2026 announcement that the Deno team is joining Cloudflare. Replace `Deno.serve` with a Workers `fetch` export, move `npm:` imports into `package.json`, migrate Deno KV data to Workers KV or SQLite-backed Durable Objects, and deploy with Wrangler.

## What Is Actually Shutting Down on Deno Deploy?

Deno Deploy shuts down in April 2027, while the open-source Deno runtime receives one year of monthly bug-fix and security updates before Deno ends upstream development. The JSR package registry stays online with its infrastructure moving to Cloudflare, and Deploy Classic had already retired separately on July 20, 2026.

According to the official announcement on the [Deno Blog (October 9, 2026)](https://deno.com/blog/cloudflare) and the companion post on the [Cloudflare Blog (October 9, 2026)](https://blog.cloudflare.com/deno-joins-cloudflare/), Ryan Dahl and the Deno team are integrating `celld` concepts into Cloudflare's open-source `workerd` runtime to improve self-hosted Workers and distributed Durable Objects. *Verified: December 2026.*

| Component | Official Status (Verified Dec 2026) | Planning Cutoff | Migration Support |
| --- | --- | --- | --- |
| Deno Deploy | Shuts down 6 months after Oct 9, 2026 | April 2027 (banner on pricing page) | Paying customers only |
| Deno Runtime | Monthly bug-fix and security releases for 1 year | ~October 2027 (stays open source) | Community fork invited |
| JSR Registry | Keeps operating; infra moving to Cloudflare | Active | None required |
| `rusty_v8` | Continued support; workerd integration planned | Active | None required |

Notice the free-tier gap: the official announcement commits migration support only for paying Deno Deploy customers. Free-tier teams should export secrets, KV data, and custom domain records immediately rather than waiting for automated tooling.

## How Does Deno Deploy Pricing Compare to Cloudflare Workers in 2026?

At identical request volumes, Cloudflare Workers Paid ($5/month base) is materially cheaper than Deno Deploy Pro ($20/month) and Builder ($200/month) because Workers includes 10 million monthly requests and charges $0.30 per extra million, versus Deno Deploy's $2.00 per extra million requests and $0.20/GiB egress fees.

All figures below come directly from the official [Deno Deploy Pricing page](https://deno.com/deploy/pricing/), [Cloudflare Workers Pricing docs](https://developers.cloudflare.com/workers/platform/pricing/) (updated Dec 21, 2026), and [Cloudflare Workers Limits docs](https://developers.cloudflare.com/workers/platform/limits/) (updated Dec 22, 2026). *Verified: December 2026.*

| Feature / Metric | Deno Deploy Free | Deno Deploy Pro | Cloudflare Workers Free | Cloudflare Workers Paid |
| --- | --- | --- | --- | --- |
| Base Monthly Price | $0/mo | $20/mo | $0/mo | $5/mo base |
| Included Requests | 1M / mo | 5M / mo (+$2.00/M) | 100,000 / day (~3M/mo) | 10M / mo (+$0.30/M) |
| Egress Bandwidth | 20 GiB / mo | 200 GiB / mo (+$0.20/GiB) | No egress fee on R2/Workers | No egress fee on R2/Workers |
| CPU Time Allowance | 10 hr active CPU / mo | 50 hr / mo (+$0.10/hr) | 10 ms / invocation | 30M CPU ms / mo (+$0.02/M ms) |
| Memory Allocation | 768 MB default (150 GiB-hr) | 768 MB default (750 GiB-hr) | 128 MB per isolate | 128 MB per isolate |
| Key-Value Storage | 1 GiB (1M reads, 500K writes) | 5 GiB (5M reads, 2.5M writes) | 1 GB (100K reads/d, 1K writes/d) | 1 GB + $0.50/GB (10M reads, 1M writes) |
| Relational SQL / D1 | Bring your own Postgres | Bring your own Postgres | 5 GB (5M row reads/d, 100K writes/d) | 5 GB + $0.75/GB (25B reads, 50M writes) |
| Custom Domains | 5 domains | 100 domains | 100 per zone | 100 per zone |

Note one upcoming 2027 Cloudflare pricing detail: if you also migrate static blobs or media into R2, R2 Standard storage rises to **$0.0185/GB-month on January 1, 2027** (existing pay-as-you-go accounts move on March 15, 2027), per the official [Cloudflare Workers Pricing docs](https://developers.cloudflare.com/workers/platform/pricing/).

For teams simultaneously dealing with Netlify or Render limits, see our companion migration guide on [Netlify 300-credit caps and Render 30-day Postgres expiry](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/netlify-render-free-tier-traps-dec2026.md).

## How Do You Migrate a Deno Deploy App to Cloudflare Workers Step by Step?

Migrating a stateless HTTP service takes under an hour with Wrangler. You replace `Deno.serve` with an ES module default export containing a `fetch` handler, move `npm:` or JSR imports into `package.json`, add a `wrangler.jsonc` configuration file, load secrets, and validate locally before switching DNS.

### Step 1: Inventory Projects, Secrets, and Data

List every active Deno Deploy project, cron schedule, custom domain, and environment variable before touching code. Export any Deno KV keys to a local JSON dump while your project is still live.

```bash
# Example: check local Deno version before exporting project assets
deno --version
mkdir -p ./cf-migration/src
cd ./cf-migration
Step 2: Initialize a Wrangler Project and Move Dependencies
Move any npm: imports out of TypeScript files into standard package.json dependencies so Wrangler's bundler resolves them cleanly.

npm init -y
npm install -D wrangler typescript @cloudflare/workers-types

Create wrangler.jsonc with an explicit compatibility_date and optional nodejs_compat flag if your code imports Node built-ins such as node:crypto or node:buffer.

{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-migrated-api",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-01",
  "compatibility_flags": ["nodejs_compat"],
  "kv_namespaces": [
    {
      "binding": "APP_KV",
      "id": "REPLACE_WITH_KV_NAMESPACE_ID"
    }
  ]
}
Step 3: Convert Deno.serve to a Workers fetch Handler
Cloudflare Workers executes standard Web API Request and Response objects, so most handler logic stays intact.

// src/index.ts
export interface Env {
  APP_KV: KVNamespace;
  API_SECRET: string;
}

export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const url = new URL(request.url);

    if (url.pathname === "/health") {
      return Response.json({ status: "ok", runtime: "workerd" });
    }

    const cached = await env.APP_KV.get(`route:${url.pathname}`);
    if (cached) {
      return new Response(cached, {
        headers: { "content-type": "application/json", "x-cache": "hit" }
      });
    }

    const payload = JSON.stringify({ path: url.pathname, ts: Date.now() });
    ctx.waitUntil(env.APP_KV.put(`route:${url.pathname}`, payload, { expirationTtl: 300 }));

    return new Response(payload, {
      headers: { "content-type": "application/json", "x-cache": "miss" }
    });
  }
};
Step 4: Upload Secrets, Dry-Run, and Deploy
Upload secrets individually through Wrangler rather than committing .env files to Git, then verify the bundle size before deploying.

npx wrangler kv namespace create APP_KV
npx wrangler secret put API_SECRET
npx wrangler deploy --dry-run
npx wrangler deploy

Keep Deno Deploy warm for 7 days after cutting DNS over to Cloudflare so you can roll back instantly if error logs spike.
Which 3 Technical Edge Cases Break Most Deno-to-Workers Migrations?
Most failed migrations trace back to three runtime differences rather than HTTP routing: missing atomic transactions in Workers KV, stricter per-invocation CPU and daily request caps on the Workers Free plan, and subtle Node/Web API or bundle-size mismatches during bundling.
1. Deno KV Atomic Transactions Have No Equivalent in Workers KV
Workers KV is eventually consistent and lacks cross-key compare-and-set (kv.atomic()). If your app relies on Deno KV for counters, rate limiters, idempotency locks, or session state, migrate those keys to SQLite-backed Durable Objects or Cloudflare D1 instead of Workers KV.
2. Workers Free Returns Error 1027 at 100,000 Daily Requests
On the Workers Free plan, Cloudflare enforces a hard 100,000 requests/day ceiling (resetting midnight UTC), 10 ms CPU per invocation, and 50 subrequests per request, per the official Cloudflare Workers Limits docs. Exceeding daily requests triggers Error 1027. Move production APIs to Workers Paid ($5/month) or offload heavy loops into Queues or Workflows.
3. npm: Specifiers, 128 MB Memory, and Subprocess Restrictions
Deno Deploy gives apps a 768 MB default memory envelope, whereas each Cloudflare Workers isolate shares 128 MB of JS heap plus WebAssembly memory. Workers also cannot spawn OS subprocesses or bundle uncompressed payloads above 64 MiB. Strip unused packages, move large static files into R2 or Workers Static Assets (25 MiB per file), and enable nodejs_compat only for built-ins you actually use.
When Should You Migrate to Cloudflare Workers vs Stay on Deno Runtime?
Migrate to Cloudflare Workers immediately if you run production traffic on Deno Deploy and want serverless edge pricing with zero egress surprises. Self-host the Deno runtime on a VPS only as a temporary bridge for subprocess-heavy tools that you plan to port to Node.js or Bun before October 2027.

Workload Profile
Best Destination
Why
Stateless HTTP APIs & webhooks
Cloudflare Workers Paid ($5/mo)
Drop-in Web Standards fetch, 10M included req/mo, fast DNS cutover
Real-time state / counters / locks
Workers + SQLite Durable Objects
Strong single-threaded consistency replacing Deno KV atomic()
Heavy CLI / PDF / FFmpeg subprocesses
VPS / Container running Node.js or Bun
Exceeds Workers 128 MB isolate memory and lacks OS subprocess access
Low-traffic hobby projects (<100K req/d)
Cloudflare Workers Free ($0/mo)
Zero credit card cliff; generous D1/R2 free allowances
Frequently Asked Questions (FAQ)
When does Deno Deploy officially shut down?
Deno Deploy shuts down in April 2027, six months after the October 9, 2026 announcement that Deno is joining Cloudflare. The official Deno Deploy pricing page currently displays a sunset banner pointing to April 2027. Aim to complete DNS cutover by March 2027 to preserve a rollback window.
Is the Deno runtime itself stopping in 2027?
Deno will ship monthly bug-fix and security updates for one year after October 9, 2026 (roughly through October 2027), then end its own upstream development. The runtime stays open source so community forks may continue maintaining it, but new production services should target Workers, Node.js, or Bun.
Does Cloudflare Workers support Deno KV directly?
No. Cloudflare Workers does not run Deno KV natively. Use Workers KV for read-heavy, eventually consistent caching (10M reads/mo on Paid), Cloudflare D1 for relational SQL data, and SQLite-backed Durable Objects for atomic transactions, counters, and strongly consistent state.
How much cheaper is Cloudflare Workers than Deno Deploy Pro?
At 5 million requests/month, Workers Paid costs $5/month base versus $20/month on Deno Deploy Pro (before extra CPU or storage). At 25 million requests/month, Workers Paid adds $4.50 for 15M extra requests ($0.30/M), totaling roughly $9.50 before CPU overages, versus $60 on Deno Deploy Pro ($20 + $40 overage).
Next Step: Model Your Infrastructure & Team Cashflow
If you are planning a 2027 engineering migration alongside global team budgets or contractor costs, explore our free, no-signup utility calculators at the LedgerNorth Calculator Hub. Check back as we expand the hub with additional migration and cost-modeling tools.