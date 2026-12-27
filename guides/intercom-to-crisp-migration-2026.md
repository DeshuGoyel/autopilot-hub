---
title: "Intercom to Crisp Migration Guide (2026 Pricing & Fin AI Cliff)"
description: "Migrate from Intercom to Crisp in 2026. Escape $85/seat and $0.99 Fin AI fees with flat $45 to $95/mo pricing, API steps, and SDK fixes."
tags:
  - intercommigration
  - crisp
  - saas
  - customersupport
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/intercom-to-crisp-migration-2026.md"
published: true
---

> Disclosure: This guide uses AI-assisted research verified against official vendor pricing pages and knowledge base documentation as of December 2026. No affiliate links are included in this guide. All pricing, quota, and API references link directly to primary sources.

## Quick Answer: How Much Does Switching from Intercom to Crisp Save in 2026?

Switching from Intercom to Crisp eliminates per-seat creep and `$0.99` Fin AI per-outcome charges. Verified December 2026, a 10-agent team on Intercom Advanced (`$85/seat/mo` annual) with 450 Fin AI outcomes pays `$1,295.50/month` (`$15,546/year`) before add-ons. Crisp Essentials costs a flat `$95/month` (`$1,140/year`) for 10 seats and roughly 450 automated AI conversations, saving `$1,200.50/month`.

## How Do Intercom and Crisp 2026 Pricing and Limits Compare?

Intercom charges on three stacked axes: per-seat subscriptions, `$0.99` per Fin AI outcome (`$1.99` on Voice), and optional add-ons like Copilot (`$29/agent/mo` annual). Crisp uses flat per-workspace pricing with bundled seats, unlimited conversations, and included AI credits for Hugo.

*Verified: December 2026* against [Intercom Plans & Fin Pricing](https://www.intercom.com/help/en/articles/9061614-fin-and-intercom-plans-explained) (updated Dec 18, 2026), [Intercom Pricing Page](https://www.intercom.com/pricing), and [Crisp Official Pricing](https://crisp.chat/en/pricing/).

| Metric or Feature | Intercom (Essential / Advanced / Expert) | Crisp (Free / Mini / Essentials / Plus) |
|---|---|---|
| Base Monthly Billing (Annual) | `$29` / `$85` / `$132` per seat/mo (Essential shown at `$19` for new customers) | `$0` / `$45` / `$95` / `$295` flat per workspace/mo |
| Base Monthly Billing (Monthly) | `$39` / `$99` / `$139` per seat/mo (self-serve monthly covers Essential & Advanced) | Same flat workspace tier (14-day full-feature free trial) |
| Agent Seats Included | 1 paid seat minimum; Lite seats: 0 / 20 / 50 | 2 / 4 / 10 / 20+ agents included (`$10/mo` per extra agent) |
| AI Resolution / Agent Pricing | Fin AI Agent: `$0.99` per outcome (`$1.99` Fin Voice); standalone 50/mo minimum | Bundled AI credits: `$0` / `$5` (~90 convos) / `$25` (~450 convos) / `$75` (~1,350 convos) |
| Inbox Copilot Add-on | 10 free convos/agent/mo, then `$29/agent/mo` annual (`$35` monthly) | AI Copilot & Hugo included within workspace tier credits |
| Extra Add-ons | Pro (Operator) from `$100/mo`; Proactive Support Plus from `$99/mo` (500 msgs) | Unlimited conversations on all plans; white label starts on Plus (`$295/mo`) |
| Customer Profile Caps | Pay-as-you-go contact scaling | 100 / 5,000 / 50,000 / 200,000 profiles |
| Extra Channel Metering | WhatsApp, SMS, bulk email campaigns, and Phone billed per usage | WhatsApp, IG DMs, SMS, Line, Viber bundled inside Essentials+ inbox |

Consider what happens at scale. For a 10-agent SaaS team resolving 450 conversations per month with AI:

- **Intercom Advanced (Annual):** `(10 x $85) + (450 x $0.99) = $1,295.50/mo` (`$15,546/yr`). Adding unlimited Copilot adds `10 x $29 = $290/mo`, pushing the total to `$1,585.50/mo` (`$19,026/yr`).
- **Crisp Essentials:** Flat `$95/mo` (`$1,140/yr`), including 10 seats, omnichannel inbox, Knowledge Base, routing rules, and ~450 automated conversations.

Even for a smaller 4-agent team with 250 Fin AI outcomes, Intercom Essential annual (`$116` seats + `$247.50` Fin = `$363.50/mo`) costs nearly four times more than Crisp Essentials (`$95/mo`) and eight times more than Crisp Mini (`$45/mo`).

## What Is the Correct Step-by-Step Sequence to Migrate from Intercom to Crisp?

Crisp attaches conversation history to existing customer profiles, so sequence matters. Import contacts first, then Help Center articles and message shortcuts, pause outgoing emails with Crisp Support, run conversation history imports via REST API or Node.js utility, and swap the web widget last.

*Verified: December 2026* from [Move from Intercom (Fin AI) to Crisp](https://help.crisp.chat/en/article/moving-from-intercom-fin-ai-17ci2r6/) (updated Dec 15, 2026) and [Import Contact Profiles](https://help.crisp.chat/en/article/how-to-import-contact-profiles-dcukz8/) (updated Nov 29, 2026):

1. **Export and import Contacts (CSV):** Export users and companies from Intercom. Format as UTF-8 CSV under 10 MB with columns `Email,Full name,Country,Segments,data.plan` (use pipe `|` delimiters for multi-segment cells). Upload in Crisp under **Contacts -> Actions -> Import Contact Profiles**.
2. **Import your public Intercom Help Center:** Keep your Intercom Help Center publicly reachable during the run. In Crisp, open **Knowledge Base -> Settings -> Data Import & Export -> Import from another Knowledge Base**, paste your Help Center URL, and import one language per run. Audit images, embeds, tables, and internal links right after.
3. **Convert Intercom macros to Message Shortcuts:** Format replies as a CSV with columns `bang,text,tag` and upload under **Settings -> Inbox Settings -> Message Shortcuts -> Import** (per [Crisp Message Shortcuts docs](https://help.crisp.chat/en/article/how-to-import-export-message-shortcuts-d6kzs0/)).
4. **Pause outbound emails before importing conversations:** Contact Crisp Support to suppress outgoing workspace emails and pause automations so historical tickets do not trigger customer notifications.
5. **Verify REST API credentials and seed records:** Create a Website Token under **Settings -> Workspace -> Advanced configuration -> REST API + MCP Server Tokens**. Save the Identifier, Key, and Website ID as environment variables and run a quick verification call (per [Crisp REST API docs](https://help.crisp.chat/en/article/how-to-use-the-rest-api-1b25hnd/)):

```bash
export CRISP_WEBSITE_ID="your-website-uuid"
export CRISP_TOKEN_IDENTIFIER="your-token-id"
export CRISP_TOKEN_KEY="your-secret-key"

# 1. Verify workspace authentication (returns HTTP 200)
curl --fail-with-body \
  --user "$CRISP_TOKEN_IDENTIFIER:$CRISP_TOKEN_KEY" \
  --header "X-Crisp-Tier: website" \
  "https://api.crisp.chat/v1/website/$CRISP_WEBSITE_ID"

# 2. Seed a single contact profile via REST API
curl --fail-with-body -X POST \
  --user "$CRISP_TOKEN_IDENTIFIER:$CRISP_TOKEN_KEY" \
  --header "X-Crisp-Tier: website" \
  --header "Content-Type: application/json" \
  -d '{"email":"alex@example.com","segments":["migrated-intercom"],"data":{"legacy_plan":"pro"}}' \
  "https://api.crisp.chat/v1/website/$CRISP_WEBSITE_ID/people/profile"

Swap the Intercom snippet for Crisp's Web Chat SDK: Install Crisp with secure backend-generated UUID v4 session tokens (CRISP_TOKEN_ID) so logged-in users preserve chat continuity across browsers:
l<script type="text/javascript">  window.$crisp = [];  window.CRISP_TOKEN_ID = "USER_BACKEND_UUID_V4_TOKEN";  window.CRISP_WEBSITE_ID = "YOUR_CRISP_WEBSITE_ID";  (function () {    const d = document;    const s = d.createElement("script");    s.src = "https://client.crisp.chat/l.js";    s.async = 1;    d.getElementsByTagName("head")[0].appendChild(s);  })();

  window.$crisp.push(["set", "user:email", ["alex@example.com"]]);window.$crisp.push(["set", "session:data", [[["user_id", "usr_9821"],["plan", "essentials"]]]]);


7. **Configure Hugo AI Agent and test handoffs:** Go to **AI Agent -> Train** and **Guidance**, simulate common customer tickets, confirm escalation routes into your human inbox, and remove the Intercom script only after a clean test cycle.

## What Are 3 Technical Edge Cases When Moving from Intercom to Crisp?

Most Intercom-to-Crisp migrations hit three predictable engineering snags: silent 2,000-character message truncation in the conversation importer, cross-account chat leakage when `CRISP_TOKEN_ID` is not cleared on logout, and partial REST updates wiping existing custom metadata.

### Edge Case 1: Official Importer Truncates Messages at 2,000 Characters

According to [Crisp's conversation import documentation](https://help.crisp.chat/en/article/how-to-import-conversations-into-crisp-x39ri7/) (updated Dec 15, 2026), the published Node.js import utility truncates text and private note bodies to **2,000 characters per message**, and the Free plan configuration skips private notes entirely. Keep an untouched JSON/JSONL archive of your Intercom exports until you audit long threads, and if full transcripts exceed 2,000 characters, split messages into sequential API posts before importing.

### Edge Case 2: Session Leakage on Shared Browsers Without Logout Resets

If your app sets `CRISP_TOKEN_ID` for authenticated users without clearing it on logout, User B signing in on the same device inherits User A's open chat history. Per the [Crisp Session Continuity docs](https://docs.crisp.chat/guides/chatbox-sdks/web-sdk/session-continuity/), never use sequential IDs, raw emails, or MD5/SHA256 email hashes as tokens. Generate a random UUID v4 per user on your backend and always run this logout cleanup sequence:

```javascript
function handleLogout() {
  window.CRISP_TOKEN_ID = null;
  window.$crisp.push(["do", "session:reset"]);
}
Edge Case 3: REST API Daily Quota Caps and Full-Object Overwrites
Crisp applies strict daily API token limits: default Website Tokens are capped at 10,000 requests/day (Plugin Tokens at 5,000/day), so bulk-migrating thousands of multi-message threads requires throttling or requesting a temporary quota bump from Crisp Support. Second, per Crisp Custom Data docs, calling Update Conversation Metas replaces the entire data object instead of merging keys. Always read the existing conversation metadata first and submit the complete key set, or use Update People Data for partial updates on contact profiles.
Should You Migrate to Crisp or Stay on Intercom?
Migrate to Crisp when flat, predictable workspace costs and unified omnichannel support matter more than enterprise workflow complexity. Stay on Intercom if your operation depends on HIPAA compliance, SAML SSO on self-serve tiers, complex outbound Product Tours, or Fin's deep Salesforce/Zendesk integrations.

Migrate to Crisp when:

Your Intercom bill is climbing rapidly past $500/month from per-seat tiers ($85 to $132/seat) and $0.99 Fin AI outcomes.
You have 4 to 20 support agents and want shared inbox, email, WhatsApp, Knowledge Base, and AI bundled into $45 to $295/month.
You prefer simple Open / Pending / Resolved inbox states and segment-based routing over multi-layer Intercom workflow builders.

Stay on Intercom when:

You qualify for Intercom's Early Stage startup discount (up to 93% off for teams under $10M raised and 15 employees) and have budget runway mapped for year-two/three renewal jumps.
You require HIPAA support, multi-brand Messenger portals, or built-in outbound Product Tours and Carousels (Proactive Support Plus).
Your support workflow is tightly coupled to Salesforce, Marketo, or Fin Voice ($1.99/outcome).
Frequently Asked Questions
Does Intercom charge extra for Copilot and outbound channels?
Yes. Every Intercom full seat gets 10 free Copilot and 10 AI auto-translation conversations per month; unlimited Copilot costs $29/agent/mo billed annually ($35 monthly). WhatsApp, SMS, bulk email campaigns, and Phone usage are also billed separately on top of seat prices.
Can Crisp import my Intercom Help Center automatically?
Yes. Under Knowledge Base -> Settings -> Data Import & Export -> Import from another Knowledge Base, paste your public Intercom Help Center URL. Keep the Intercom Help Center live until completion, import one language at a time, and inspect images, tables, and embeds afterward.
How does Crisp count AI agent usage compared to Fin AI?
Intercom bills $0.99 per resolved Fin outcome across all plans. Crisp bundles monthly AI credits directly into each workspace tier ($5 on Mini for ~90 automated conversations, $25 on Essentials for ~450, $75 on Plus for ~1,350), eliminating surprise per-resolution spikes for moderate volumes.
Does switching from Intercom to Crisp move my workflows and automations?
No. Neither Crisp's importer nor third-party migration tools transfer Intercom workflow builders, bot trees, or Fin Procedures. You must map Intercom tags to Crisp segments, macros to Message Shortcuts CSVs, and routing rules manually inside Crisp's Inbox and Hugo AI settings.
What happens to old Intercom file attachments after closing my account?
Exported conversation links that point back to Intercom-hosted files break once your Intercom workspace closes. Download critical customer attachments locally or verify they are re-hosted in Crisp before terminating your Intercom subscription.
Related Migration Guides & Free Calculators
Cutting support SaaS spend pairs well with auditing analytics and automation cliffs across your stack:

Google Analytics to Plausible Setup Guide (2026) for dropping cookie banners and GA4's 2-month default Exploration cap.
Calendly to Cal.com Migration Guide (2026) for cutting per-seat scheduling costs with open-source alternatives.

For free interactive SaaS ROI, contractor-vs-EOR, and operational cost calculators, visit the LedgerNorth Calculator Hub.