---
title: "Cloudflare R2 Price Hike 2027: Backblaze B2 & Wasabi Guide"
description: "Cloudflare R2 Standard storage rises 23.3% on Jan 1, 2027 to $0.0185/GB. Compare Backblaze B2 and Wasabi pricing with rclone migration steps and fixes."
tags: ["cloudflare-r2", "object-storage", "backblaze-b2", "migration"]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/cloudflare-r2-price-hike-2027-backblaze-wasabi-migration.md"
published: true
---

*Disclosure: This guide uses AI-assisted research verified against official vendor documentation as of December 2026. It contains one clearly labeled affiliate link for workflow automation (Make) and links to free LedgerNorth calculators.*

# Cloudflare R2 Price Hike 2027: Migrate to Backblaze B2 or Wasabi

**TL;DR (Quick Answer):** Starting January 1, 2027, Cloudflare R2 Standard storage rises 23.3% from $0.015 to $0.0185 per GB-month ($18.50/TB) for new pay-as-you-go accounts, and on March 15, 2027 for existing accounts. Backblaze B2 ($6.95/TB) and Wasabi ($7.99/TB) cut base storage bills by up to 62% while remaining S3-compatible.

## What Changed in Cloudflare R2 Pricing for 2027?

Cloudflare announced a Standard storage increase on December 8, 2026, raising pay-as-you-go storage from $0.015 to $0.0185 per GB-month. All other rates remain unchanged, including free internet egress, Infrequent Access storage ($0.01/GB-month), Class A operations ($4.50 per million), and Class B operations ($0.36 per million).

According to the official [Cloudflare R2 Pricing Docs](https://developers.cloudflare.com/r2/pricing/) and [R2 Changelog](https://developers.cloudflare.com/changelog/product/r2/) (`Verified: December 2026`):

- **New pay-as-you-go accounts (on or after January 1, 2027):** Pay $0.0185/GB-month immediately.
- **Existing pay-as-you-go accounts (before January 1, 2027):** Keep $0.015/GB-month until March 15, 2027, then move to $0.0185/GB-month.
- **Contract customers:** Retain current rates until contract renewal.
- **Free tier (Standard storage only):** First 10 GB-month, 1 million Class A requests, and 10 million Class B requests remain free every month.
- **Billing rounding rule:** Cloudflare rounds usage up to the next billing unit. Storing 1.1 GB-month bills as 2 GB-month, and 1,000,001 Class A operations bill as 2 million.
- **Additional bucket fee:** First 100,000 buckets per account are included, then $0.10 per extra bucket per month.

Cloudflare also deprecated legacy R2 custom domain API routes (`/accounts/{account_id}/r2/buckets/{bucket_name}/custom_domains`) on December 7, 2026. They stop working on **June 30, 2027** and must be replaced with `/domains/custom`.

## How Does Cloudflare R2 Compare to Backblaze B2 and Wasabi in 2027?

At $18.50 per TB-month (1,000 GB basis), Cloudflare R2 costs 2.66x more than Backblaze B2 ($6.95/TB) and 2.31x more than Wasabi ($7.99/TB) for raw storage. However, Cloudflare R2 still includes unlimited direct egress, while Backblaze caps free direct egress at 3x monthly storage unless routed through a partner CDN.

| Metric (`Verified: December 2026`) | Cloudflare R2 (2027 Standard) | Backblaze B2 (PAYG) | Wasabi Hot Cloud (PAYG) |
| --- | --- | --- | --- |
| Storage Rate (per TB-mo) | $18.50 ($0.0185/GB-mo) | $6.95 ($0.00695/GB-mo) | $7.99 ($0.0078/GB-mo) |
| Free Storage Allowance | 10 GB-month | 10 GB | None (1 TB minimum charge) |
| Direct Egress Fee | Free (unlimited) | Free up to 3x stored, then $0.01/GB | Free (subject to fair use) |
| Partner CDN Egress | Native (Cloudflare) | Free unlimited (Cloudflare, Fastly, bunny.net) | Free |
| Write / List API Fees | $4.50 / million (Class A) | Free (Class A, B, C) | Free |
| Read API Fees | $0.36 / million (Class B) | Free (Class A, B, C) | Free |
| Minimum Storage Duration | None (Standard) | None | 90 days (30 days on RCS) |
| Primary Docs Source | [Cloudflare R2 Pricing](https://developers.cloudflare.com/r2/pricing/) | [Backblaze B2 Pricing](https://www.backblaze.com/cloud-storage/pricing) | [Wasabi Pricing](https://wasabi.com/pricing) |

### What Is the Real Monthly Bill at 10 TB and 50 TB?

For storage-heavy workloads (backups, raw video archives, AI training datasets, static SaaS uploads) where egress stays under 3x stored volume, switching 50 TB from R2 to Backblaze B2 saves $577.50 per month ($6,930/year) before counting R2 operation fees.

- **10 TB stored, 5 TB egress:** R2 costs ~$185.00/mo plus API calls. Backblaze B2 costs $69.50/mo (within 30 TB free egress). Wasabi costs $79.90/mo.
- **50 TB stored, 20 TB egress:** R2 costs ~$925.00/mo plus API calls. Backblaze B2 costs $347.50/mo. Wasabi costs $399.50/mo.
- **10 TB stored, 100 TB direct egress (no CDN):** R2 stays ~$185.00/mo plus Class B reads. Backblaze B2 charges 70 TB overage at $0.01/GB ($700), totaling $769.50/mo unless fronted by Cloudflare CDN.

Check your actual storage-to-egress ratio before moving a single bucket.

## How Do You Migrate Off Cloudflare R2 Step by Step?

Because R2, Backblaze B2, and Wasabi all expose S3-compatible APIs, you can migrate zero-downtime using `rclone` with server-side concurrency and checksum verification. Cloudflare R2 charges zero egress during transfer out, making the switch free on bandwidth.

### Step 1: Configure `rclone` Remotes for R2 and Backblaze B2

Save the following remotes in `~/.config/rclone/rclone.conf` (replace placeholders with your API keys and endpoint URLs):

```ini
[r2]
type = s3
provider = Cloudflare
access_key_id = YOUR_R2_ACCESS_KEY
secret_access_key = YOUR_R2_SECRET_KEY
endpoint = https://<ACCOUNT_ID>.r2.cloudflarestorage.com
acl = private
no_check_bucket = true

[b2]
type = s3
provider = Other
access_key_id = YOUR_B2_KEY_ID
secret_access_key = YOUR_B2_APP_KEY
endpoint = https://s3.us-west-004.backblazeb2.com
acl = private

For Wasabi, set provider = Wasabi and use your regional endpoint (for example https://s3.wasabisys.com).
Step 2: Run a Dry Run, Full Sync, and Integrity Check
Always test with --dry-run before transferring production buckets, then execute the sync and compare checksums:

# 1. Verify objects without copying
rclone sync r2:prod-assets b2:prod-assets-backup --dry-run --stats=10s

# 2. Run multi-threaded migration (adjust transfers for your VM bandwidth)
rclone sync r2:prod-assets b2:prod-assets-backup \
  --transfers=16 \
  --checkers=32 \
  --fast-list \
  --s3-chunk-size=64M \
  --progress

# 3. Verify parity between R2 and destination
rclone check r2:prod-assets b2:prod-assets-backup --one-way
Step 3: Update Deprecated R2 Custom Domain API Calls (If Staying on R2)
If you keep hot buckets on R2, migrate legacy /custom_domains API automation before the June 30, 2027 sunset:

curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/domains/custom" \
  --request POST \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --json '{ "domain": "assets.example.com", "zoneId": "<ZONE_ID>", "enabled": true }'

Note the two breaking schema changes from the Cloudflare R2 Changelog: send zoneId instead of zoneTag, and explicitly include enabled.
What 3 Technical Edge Cases Break R2 Migrations?
Three operational traps catch teams off guard during object-storage migrations: Wasabi's 90-day deleted-object penalty, Backblaze B2's 3x direct egress billing cliff, and missing CDN proxy headers when replacing R2 public domains.

Wasabi 90-Day Minimum Retention Charge: On Wasabi pay-as-you-go plans, deleting or overwriting an object before 90 days still bills it as deleted storage for the remaining period (Wasabi Pricing FAQ). Fix: Keep high-churn temp files, CI build artifacts, and daily rotating logs on Backblaze B2 (zero minimum duration) or R2 instead of Wasabi.
Backblaze B2 3x Egress Overage Shock: Direct downloads above 3x your average monthly stored bytes cost $0.01/GB flat. For a 1 TB bucket serving 20 TB of uncached downloads, egress adds $170/month. Fix: Put public assets behind Cloudflare CDN using a proxied CNAME pointing to your B2 bucket endpoint so downloads fall under Backblaze's free CDN partner allowance (no egress fee).
rclone Multipart & Class A Operation Spikes: Running rclone sync without --fast-list issues one ListObjects call per prefix, burning R2 Class A quotas ($4.50/M) on deep directory trees. Fix: Always pass --fast-list and raise --s3-chunk-size=64M for large media files to reduce multipart PUT requests.
Should You Migrate Off Cloudflare R2 or Stay?
Stay on Cloudflare R2 if your buckets are small (under 1 TB), read-heavy through Cloudflare Workers, or have high direct uncached egress exceeding 3x your stored data. Migrate to Backblaze B2 or Wasabi when raw capacity dominates your bill.

Stay on Cloudflare R2 when: You store under 500 GB, serve frequent uncached video or downloads directly from R2, or depend tightly on low-latency Cloudflare Workers bindings (see our Vercel Pricing Cliff & Cloudflare Workers guide and Deno Deploy to Cloudflare Workers migration guide).
Migrate to Backblaze B2 when: You store 1 TB+ of backups, app uploads, or media assets and want zero minimum duration fees plus free CDN partner egress via Cloudflare or Fastly.
Migrate to Wasabi when: You hold 1 TB+ of cold or warm archival data that rarely changes and stays stored for at least 90 days.

To automate monthly storage billing alerts or webhook-driven bucket audits across Slack and email without maintaining custom cron servers, tools like Make (affiliate link) can trigger threshold alerts whenever S3 usage crosses your budget.

You can also model ongoing cloud, SaaS, and payroll trade-offs using our free LedgerNorth Calculator Hub.
Frequently Asked Questions (FAQ)
When does the Cloudflare R2 price increase take effect?
New pay-as-you-go accounts created on or after January 1, 2027 pay $0.0185/GB-month immediately. Existing pay-as-you-go accounts keep $0.015/GB-month until March 15, 2027, while contract customers remain on current pricing until renewal.
Does Cloudflare R2 still have zero egress fees in 2027?
Yes. Cloudflare confirmed in its December 8, 2026 R2 changelog that internet egress remains completely free across both Standard and Infrequent Access storage tiers. Only the Standard storage capacity rate increased.
Is Backblaze B2 cheaper than Cloudflare R2 for public media?
Yes for storage ($6.95/TB vs $18.50/TB), provided you route public traffic through a supported CDN partner such as Cloudflare, Fastly, or bunny.net. Direct uncached downloads above 3x monthly stored volume incur $0.01/GB overage fees.
Can I keep Cloudflare CDN in front of Backblaze B2 without egress fees?
Yes. Backblaze lists Cloudflare as a partner CDN with unlimited free egress. Configure a public B2 bucket and create a proxied CNAME record in Cloudflare DNS pointing your custom subdomain to the bucket's B2 hostname.
Primary Sources (Verified: December 2026)
Cloudflare R2 Official Pricing Documentation
Cloudflare R2 Changelog (Dec 7-8, 2026 updates)
Backblaze B2 Cloud Storage Pricing
Wasabi Hot Cloud Storage Pricing
Wasabi Pay-As-You-Go Pricing FAQ