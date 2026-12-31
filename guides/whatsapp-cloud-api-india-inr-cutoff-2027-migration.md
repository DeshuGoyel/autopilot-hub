---
title: "WhatsApp API India 2027: INR Billing Cutoff & v27 Migration"
description: "India WhatsApp Cloud API stops non-INR delivery Jan 1, 2027. Check Meta INR rates, Graph API v21.0 deprecation, BSP pricing, and migration steps now."
tags:
  - devops
  - cloud
  - migration
  - engineering
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/whatsapp-cloud-api-india-inr-cutoff-2027-migration.md"
published: true
---
title: "WhatsApp API India 2027: INR Billing Cutoff & v27 Migration"
description: "India WhatsApp Cloud API stops non-INR delivery Jan 1, 2027. Check Meta INR rates, Graph API v21.0 deprecation, BSP pricing, and migration steps now."
published: true
tags: ["whatsappapi", "india", "meta", "migration"]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/whatsapp-cloud-api-india-inr-cutoff-2027-migration.md"

Disclosure: This guide uses AI-assisted research and contains an affiliate link for Make. If you sign up through our link, we may earn a commission at no extra cost to you. All Meta rates, API deprecation dates, and BSP pricing below are independently verified.

**Verified: December 2026**

# WhatsApp API India 2027: INR Billing Cutoff & v27 Migration

**Quick Answer:** Starting **January 1, 2027**, Meta stops delivering all WhatsApp Cloud API messages (including OTPs, order alerts, and customer replies) from non-INR Messaging accounts whose `Sold-To` country in Meta Billing Hub is **India**. Migrate to INR via Meta Billing Hub or the Currency Migration API and upgrade hardcoded `/v21.0/` endpoints to **Graph API v27.0** before **January 21, 2027**.

## What Happens on January 1, 2027 for India WhatsApp Cloud API Accounts?

According to [Conferbot](https://www.conferbot.com/blog/whatsapp-api-india-inr-billing-deadline), [DQChannels](https://www.dqchannels.com/news/whatsapp-inr-billing-deadline-zoho-desk-businesses-must-do-before-2027), and [Serri AI](https://serri.ai/blog/whatsapp-api-changes-2027), any eligible customer with `Sold-To` country set to **India** in Meta Billing Hub (including BSPs, Tech Providers, and directly integrated Cloud API businesses) must migrate every WhatsApp Business Account (WABA / Messaging account) to **INR** by **December 31, 2026**.

Unlike a marketing-only pause, non-INR Messaging accounts face a **total delivery halt** on January 1, 2027. Transactional alerts, login OTPs, utility updates, and live customer service replies all stop delivering until the account bills in INR with a valid payment method on file.

### Key 2027 WhatsApp Platform Deadlines to Track

Per [Serri AI](https://serri.ai/blog/whatsapp-api-changes-2027) and [StartMessaging](https://startmessaging.com/blog/whatsapp-graph-api-v21-deprecation), plan for four dated milestones:

- **January 1, 2027:** India INR billing cutoff (all messages halt on non-INR accounts for `Sold-To: India`).- **January 21, 2027:** **Graph API v21.0** is removed; hardcoded `/v21.0/` requests fail. Upgrade to **v27.0**.- **July 1, 2027:** Brazil BRL billing cutoff (same enforcement pattern for `Sold-To: Brazil`).- **October 13, 2027:** Marketing templates leave the Cloud API and must move to the dedicated **Marketing Messages API** (utility, auth, and service messages remain on Cloud API).- **Quarterly Rate Windows:** Meta reviews rate cards on Jan 1, Apr 1, Jul 1, and Oct 1 with at least 1 month notice.

## What Is the Official Meta India INR Rate Card for 2027?

Meta's India INR rate card (effective **October 1, 2026**, excluding **18% GST**) is published across [Automation Partner](https://automationpartner.in/blogs/whatsapp-business-api-pricing-india-2027.html), [CloudAlls](https://www.cloudalls.com/insights/whatsapp-business-api-cost-india/), and [VrikshaTech](https://www.vrikshatech.com/index.php/guides/whatsapp-business-api-pricing-india):

Message Category
Official Meta India Rate (INR, excl. 18% GST)
Billing Notes
Marketing
INR 0.8631 / msg
~7.5x the cost of utility or authentication
Utility
INR 0.1150 / msg
Charged even inside 24-hr window since Oct 1, 2026
Authentication (Domestic)
INR 0.1150 / msg
Standard domestic OTP templates
Authentication (International)
INR 2.4971 / msg
International OTP delivery
Service (User-Initiated)
First 1,000/mo free, then INR 0.1150 / msg
Per business number; halts if no payment method on file

*Note on Free Entry Points:* Click-to-WhatsApp ads open a free messaging window (sources cite 72 hours up to 7 days depending on entry rules; verify the active window on your specific ad campaign in Meta Business Manager before budgeting).

### Worked Monthly Cost Example (India Direct Cloud API)

For a growing D2C or SaaS team sending **10,000 marketing + 5,000 utility + 20,000 domestic auth + 3,000 service messages** (1,000 free, 2,000 billed):

- Marketing: `10,000 * 0.8631` = **INR 8,631.00**- Utility: `5,000 * 0.1150` = **INR 575.00**- Authentication: `20,000 * 0.1150` = **INR 2,300.00**- Service (paid): `2,000 * 0.1150` = **INR 230.00**- **Subtotal (excl. GST):** **INR 11,736.00**- **Total incl. 18% GST:** **INR 13,848.48**

## How Do India BSP Markups Compare Against Meta Cloud API Direct?

Based on pricing checked October 29, 2026 by [CodingClave](https://codingclave.com/guides/whatsapp-api-pricing-india-2026-comparison) and [CXWizard](https://cxwizard.app/blog/best-whatsapp-chatbots-india):

Provider
Base Subscription
Marketing / msg
Utility / msg
Markup / Notes
Meta Cloud API Direct
INR 0 / mo
INR 0.8631
INR 0.1150
0% markup (+18% GST)
Gupshup Self-Serve
INR 0 / mo
~INR 0.86 + markup
~INR 0.21
~$0.001/msg markup
AiSensy Basic
INR 1,500/mo (INR 1,350/mo yearly)
INR 1.09
INR 0.145
Free tier available
Interakt Starter
INR 3,499/qtr (Growth INR 2,799/mo)
INR 0.970
INR 0.160
Shared inbox & Shopify tools
WATI Growth
INR 2,999/mo (INR 2,199/mo yearly)
INR 1.0357
INR 0.1495
No-code bot builder

## How Do You Migrate to INR and Upgrade to Graph API v27.0?

### Step 1: Audit `Sold-To` Country and Currency in Meta Billing Hub

Open **Meta Business Suite > Billing & Payments > Accounts**.
Confirm `Sold-To` country is **India** and check every WABA's billing currency.
Add an eligible **INR payment method** (Indian card/netbanking/credit line supported by Meta Billing Hub).
If migrating programmatically, trigger Meta's **Currency Migration API** (launched June 1, 2026) for standard WABAs, then verify the migrated WABA ID returns `currency: "INR"`.

### Step 2: Find and Replace Hardcoded `/v21.0/` Endpoints

Run this bash scan across your repository before **January 21, 2027**:

```bash
Find hardcoded deprecated Graph API versions (v21.0 or older)
grep -rnE "graph.facebook.com/v(1[0-9]|2[0-1]).0" ./src ./services ./config```

### Step 3: Verify Health on Graph API v27.0 (`curl` + Node.js)

Test your Messaging account on `v27.0` before shipping to production:

```bashexport WABA_ID="YOUR_WABA_ID"export PHONE_NUMBER_ID="YOUR_PHONE_NUMBER_ID"export META_TOKEN="YOUR_SYSTEM_USER_TOKEN"
1) Check WABA currency and status on Graph API v27.0
curl -sS "https://graph.facebook.com/v27.0/${WABA_ID}?fields=id,name,currency,account_review_status" -H "Authorization: Bearer ${META_TOKEN}"
2) Send a smoke-test message via v27.0
curl -sS -X POST "https://graph.facebook.com/v27.0/${PHONE_NUMBER_ID}/messages" -H "Authorization: Bearer ${META_TOKEN}" -H "Content-Type: application/json" -d '{"messaging_product": "whatsapp","to": "91XXXXXXXXXX","type": "text","text": { "body": "v27.0 + INR billing smoke test OK" }}'```

And a clean Node.js wrapper with explicit version pinning and retryable error logging:

```javascriptconst GRAPH_VERSION = process.env.META_GRAPH_VERSION || "v27.0";const BASE_URL = https://graph.facebook.com/${GRAPH_VERSION};

export async function sendWhatsAppMessage(phoneNumberId, token, payload) {const res = await fetch(${BASE_URL}/${phoneNumberId}/messages, {method: "POST",headers: {Authorization: Bearer ${token},"Content-Type": "application/json",},body: JSON.stringify({ messaging_product: "whatsapp", ...payload }),});

const data = await res.json();if (!res.ok) {const err = data?.error || {};throw new Error(WhatsApp API ${res.status} (code ${err.code}): ${err.message});}return data;}```

## What Are the 3 Migration Edge Cases Most Teams Miss?

**Coexistence & Authorized Agents Are Excluded:** WABAs using **WhatsApp Business Coexistence** (same phone number running on both the mobile app and Cloud API) and **Authorized Agents** accounts are **excluded** from Meta's automated Currency Migration API. Do not wait on a bulk script for these numbers; prepare to onboard a new dedicated number if the account blocks automated INR migration.
**Hardcoded `/v21.0/` Calls Break Silently on January 21, 2027:** Even after passing the January 1 INR cutoff, legacy webhook handlers, Zapier/n8n custom HTTP nodes, and microservice SDKs pinned to `/v21.0/` stop working on January 21, 2027. Check serverless cron jobs and retry queues as well as main app code.
**Promotional Wording Triggers 7.5x Marketing Reclassification:** Including upsell phrasing, discount codes, or vague promotional CTAs inside a **Utility** template causes Meta to reclassify it as **Marketing** (`INR 0.8631` instead of `INR 0.1150` per message). Keep order confirmations, invoices, and OTPs strictly transactional.

## Which Path Should You Choose? (Decision Matrix)

Team Profile
Best Path
Why
Engineering team, 50k+ msgs/mo
Meta Cloud API Direct (INR) + v27.0
0% BSP markup saves INR 0.10 to 0.23 per marketing message
Ops/marketing team, no backend devs
AiSensy / Interakt / WATI
Turnkey team inbox, broadcasts, and faster setup despite markup
Multi-app workflow automation
Make + Cloud API Direct
Visual webhook routing without maintaining custom retry queues
Running WhatsApp Coexistence
Manual migration / new number
Excluded from automated Currency Migration API

For teams that want to route WhatsApp `v27.0` webhooks into CRMs, Google Sheets, or Slack without maintaining custom retry servers, [Make](https://www.make.com/en/register?pc=autopilothub) connects directly to HTTP/webhook endpoints (affiliate link).

## Frequently Asked Questions (FAQ)

### Do OTPs and customer replies also stop on January 1, 2027?Yes. For eligible accounts (`Sold-To: India`) still on non-INR billing on January 1, 2027, Meta halts delivery for all message categories, including OTPs, utility alerts, marketing templates, and service replies.

### Is the first 1,000 service messages per month still free in India?Yes. Each business number gets its first **1,000 service messages per month free**, after which service messages bill at **INR 0.1150/msg** (excl. 18% GST). A valid payment method must remain on file to prevent delivery interruptions.

### Does Graph API v21.0 deprecation happen on the same day as the INR cutoff?No. The India INR billing cutoff is **January 1, 2027**, while **Graph API v21.0** is removed 20 days later on **January 21, 2027**. Plan to verify both in the same sprint.

### When do marketing templates move off the Cloud API?Meta sets **October 13, 2027** as the transition date for moving marketing templates to the dedicated **Marketing Messages API**. Utility, authentication, and service messages remain on Cloud API.

## Related API Migration Guides

- [OpenAI Deprecated Models Migration Guide 2027](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/openai-deprecated-models-migration-2027.md)- [Gemini API Price Hike Jan 2027 Migration Guide](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/gemini-api-price-hike-jan-2027-migration.md)- [Autopilot Hub Tools & Guides Index](https://deshugoyel.github.io/autopilot-hub/)