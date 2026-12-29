---
title: "OpenAI Deprecated Models Migration (2027): GPT-4o & o3 Cutoffs"
description: "GPT-4o and GPT-4.1 shut down Jan 14, 2027. Check full OpenAI and Claude deprecation dates, GPT-6 Luna pricing, breaking params, and migration code."
tags: [openai, ai-api, migration, llm]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/openai-deprecated-models-migration-2027.md"
published: true
---

*Disclosure: Verified December 2026. This guide includes an affiliate link to Make (marked below), which may earn a commission at no extra cost to you if you sign up. All technical dates, pricing, and breaking API changes are sourced directly from official documentation and verified engineering reports.*

## Quick Answer: When Do GPT-4o, GPT-4.1, and o3 Shut Down?

OpenAI shut down `gpt-5`, `gpt-5-pro`, `o3`, and `o3-pro` on December 11, 2026. Next, `tts-1`, `tts-1-hd`, and `gpt-4o-mini-tts` retire on January 6, 2027, followed by `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, and `gpt-4.1-mini` on January 14, 2027. Their listed replacement, `gpt-6-luna`, cuts token costs by roughly 95% but reasons by default and breaks `temperature` and function calling unless you pass `reasoning_effort="none"`.

If your production app, SaaS workflow, or automation still hardcodes legacy model IDs, requests after each cutoff fail immediately with HTTP `404 model_not_found` on OpenAI or `404 not_found_error` on Anthropic. Use this engineering migration guide to audit active endpoints, avoid silent breaking parameters, and finish cutovers before traffic drops.

## Which OpenAI and Anthropic Models Are Shutting Down (Dec 2026 to Apr 2027)?

Between August 2026 and April 2027, both OpenAI and Anthropic are retiring legacy text, reasoning, audio, and realtime endpoints on staggered schedules. The highest-impact deadline for most teams is January 14, 2027, when standard `gpt-4o` and `gpt-4.1` API snapshots go offline. Cross-check every pinned model string against the verified schedule below.

| Shutdown Date | Status (Dec 2026) | Deprecated Model IDs / Endpoints | Recommended Replacement | Key Caveat |
|---|---|---|---|---|
| Aug 26, 2026 | Retired | OpenAI Assistants API | Responses API + Conversations API | Requires state-management refactor |
| Oct 23, 2026 | Retired | `gpt-3.5-turbo`, `gpt-3.5-turbo-0125`, `gpt-4o-2024-05-13` | `gpt-5.6-terra` (for 3.5) | Azure runs `gpt-4o-2024-05-13` until Jan 14, 2027 |
| Dec 11, 2026 | Retired | `gpt-5`, `gpt-5-pro`, `o3`, `o3-pro`, `gpt-5-mini`, `gpt-5-nano` | `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna` | Use `reasoning.mode: pro` in Responses API for pro variants |
| Dec 15, 2026 | Retired | New self-serve fine-tuning jobs | Base model migrations | Existing fine-tuned models run until base retires |
| Jan 6, 2027 | Upcoming | `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` (2025-03-20, 2025-12-15) | `gpt-realtime-2.1-mini` | Test voice latency and output format before cutover |
| Jan 11, 2027 | Upcoming | `GPT-5.2`, `GPT-5.4`, `GPT-5.4 mini` (EU residency + fast/priority tier) | Standard processing or `GPT-6.2` family | Affects EU data-residency fast/priority routing only |
| Jan 14, 2027 | Upcoming | `gpt-4o` (2024-08-06, 2024-11-20), `gpt-4o-mini` (2024-07-18), `gpt-4.1`, `gpt-4.1-mini` | `gpt-6-luna` | Azure extends core snapshots to Apr 14, 2027 |
| Jan 20, 2027 | Upcoming | `gpt-realtime`, `gpt-4o-realtime`, `gpt-audio`, `gpt-4o-audio` (and mini variants) | `gpt-realtime-2.1` / `2.1-mini`, `gpt-audio-1.5` | Audio transcription snapshot `2025-03-20` moves to `2025-12-15` |
| Jan 22, 2027 | Upcoming | Anthropic `claude-opus-4-5`, `claude-opus-4-5-20251101` | `claude-opus-5-6` or `claude-opus-5-5` | Pricing drops from $5/$25 to $4/$20 per 1M tokens |
| Feb 26, 2027 | Upcoming | `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe` | `gpt-live-transcribe` or `gpt-transcribe` | Includes the Dec 2025 transcribe snapshot |
| Apr 1, 2027 | Upcoming | `gpt-5.1`, `gpt-5.4-nano`, `gpt-5.3-codex` | `gpt-6.2-sol` or `gpt-6-luna` | Plan coding-agent evals ahead of Q2 |

*Sources: [OpenAI API Deprecations](https://developers.openai.com/api/docs/deprecations), [The Tech Bag (Dec 28, 2026)](https://www.thetechbag.com/blog/ai-models-shutting-down-january-gpt-4o-claude-opus-4-5), [Kizzy Consulting (Dec 2026)](https://kizzyconsulting.com/gpt-4o-gpt-4-1-api-shutdown/), [Setapp AI Deprecations Tracker](https://ai.setapp.com/blog/ai-model-deprecations-and-retirements), and [FlyingCaps Shutdown Guide](https://flyingcaps.com/blog/ai-model-shutdowns-dec-2026-jan-2027).*

## How Much Does GPT-6 Luna Cost Compared to GPT-4o?

Switching from `gpt-4o` to `gpt-6-luna` lowers unit API costs by more than 95% (Verified: December 2026). Standard `gpt-4o` is billed at **$2.50 per 1M input tokens and $10.00 per 1M output tokens**, whereas `gpt-6-luna` is listed at **$0.10 per 1M input tokens and $0.50 per 1M output tokens** (96% cheaper input and 95% cheaper output).

| Model | Input Cost (per 1M) | Output Cost (per 1M) | Monthly Cost (50M in / 10M out) | Monthly Savings vs GPT-4o |
| :--- | :--- | :--- | :--- | :--- |
| `gpt-4o` (retires Jan 14, 2027) | $2.50 | $10.00 | $225.00 | Baseline |
| `gpt-6-luna` (replacement) | $0.10 | $0.50 | $10.00 | $215.00 (95.6%) |
| `claude-opus-4-5` (retires Jan 22, 2027) | $5.00 | $25.00 | $500.00 | Legacy Anthropic |
| `claude-opus-5-6` (replacement) | $4.00 | $20.00 | $400.00 | $100.00 (20.0% vs 4.5) |

Keep in mind that if you leave reasoning enabled on `gpt-6-luna`, hidden reasoning tokens increase output volume. Benchmark real prompts with reasoning turned off versus enabled before locking your monthly budget. If you are also recalculating free-tier LLM or serverless hosting caps after recent 2026 cuts, check our [Groq free-tier cut alternatives guide](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/groq-free-tier-cut-alternatives-2026.md) and our [Deno Deploy to Cloudflare Workers migration guide](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/deno-deploy-shutdown-migrate-cloudflare-workers-2027.md).

## How Do You Audit Your Codebase and Migrate to GPT-6 Luna?

Start by scanning your organization's live model catalog via `GET /v1/models` to flag any model exposing a `shutdown_date`, then replace pinned strings and remove incompatible sampling parameters. Run the two copy-pasteable Python scripts below to inventory retiring models and verify a safe Chat Completions call on `gpt-6-luna`.

### Step 1: Scan Active OpenAI Models for Upcoming Shutdown Dates

```python
import os
import requests

api_key = os.environ["OPENAI_API_KEY"]
resp = requests.get(
    "https://api.openai.com/v1/models",
    headers={"Authorization": f"Bearer {api_key}"},
    timeout=30,
)
resp.raise_for_status()

models = resp.json().get("data", [])
expiring = [m for m in models if m.get("shutdown_date")]

for m in sorted(expiring, key=lambda x: x["shutdown_date"]):
    print(f"{m['shutdown_date']} | {m['id']}")
Step 2: Safe Migration Pattern for Function Calling on GPT-6 Luna
from openai import OpenAI

client = OpenAI()

# Legacy gpt-4o calls often passed temperature=0.2 alongside tools.
# On gpt-6-luna, reasoning is ON by default and rejects temperature
# and Chat Completions function calling unless reasoning_effort="none".
response = client.chat.completions.create(
    model="gpt-6-luna",
    reasoning_effort="none",
    temperature=0.2,
    messages=[
        {"role": "system", "content": "Extract structured ticket metadata."},
        {"role": "user", "content": "Billing failed on invoice #4821."},
    ],
    tools=[
        {
            "type": "function",
            "function": {
                "name": "flag_invoice",
                "description": "Flag a billing invoice for review",
                "parameters": {
                    "type": "object",
                    "properties": {"invoice_id": {"type": "string"}},
                    "required": ["invoice_id"],
                },
            },
        }
    ],
)

print(response.choices[0].message)

For no-code teams running webhooks, Slack alerts, or multi-step AI routing outside Python, centralizing your model variable in one automation layer prevents silent outages across dozens of scattered scripts. You can monitor API error webhooks or route fallback prompts cleanly through Make (affiliate link), which lets you swap model IDs and handle HTTP 404 fallback branches visually without redeploying backend containers.
What Technical Edge Cases Break During a 2027 LLM Migration?
Even when you update every model string in Git, three recurring migration traps cause silent 400 or 404 failures in production. Review these edge cases in staging before flipping your production environment variables.
1. Reasoning-by-Default Rejects temperature and Tool Calls
Unlike gpt-4o, gpt-6-luna runs with reasoning enabled by default. Passing temperature, top_p, or Chat Completions tools while reasoning is active triggers API validation errors. Fix this by explicitly passing reasoning_effort="none" for deterministic extraction and function-calling routes, or moving reasoning + tools workflows to the Responses API. On Anthropic (2026-10-21 API version and newer), temperature, top_p, and top_k were removed and return 400, so strip them globally when moving claude-opus-4-5 to claude-opus-5-6.
2. The Double-Migration Trap on Transcription Models
OpenAI's official notice instructs teams using gpt-4o-mini-transcribe-2025-03-20 to migrate to gpt-4o-mini-transcribe-2025-12-15 by January 20, 2027. However, gpt-4o-mini-transcribe (including the December 2025 snapshot) is scheduled to retire on February 26, 2027. Skip the intermediate hop and migrate directly to gpt-transcribe or gpt-live-transcribe once so you do not run two migrations in five weeks.
3. Platform Date Mismatches (Azure vs OpenAI vs n8n Nodes)
Do not assume ChatGPT app, OpenAI API, and Azure OpenAI share one cutoff. GPT-4o exited the ChatGPT app on February 13, 2026, retires on the OpenAI API on January 14, 2027, and continues on Azure OpenAI until April 14, 2027 for 2024-08-06, 2024-11-20, gpt-4o-mini, and gpt-4.1 (with fine-tuned Azure GPT-4o running until October 1, 2027). Meanwhile, older n8n OpenAI Chat Model nodes silently default to gpt-5-mini (versions 2.5 to 3.5.4) or gpt-4o-mini / gpt-4.1-mini (older releases). Upgrade n8n to 4.20+ and audit every pinned node field manually.
Which Target Model Should You Choose?
Selecting a replacement depends on whether your workload prioritizes lowest token cost, multi-step reasoning, or high-accuracy code and prose generation. Use this unbiased decision matrix before running your evaluation suite.

Workload Type
Recommended Target
Why It Fits
Main Trade-Off
High-volume extraction, classification, tool routing
gpt-6-luna (reasoning_effort="none")
95%+ cheaper than gpt-4o with low latency
Rejects temperature and tools if reasoning stays on
Deep reasoning, replacing o3 / o3-pro / gpt-5-pro
gpt-6.2-sol (reasoning.mode: pro)
Matches legacy reasoning tiers in Responses API
Higher latency and token overhead than gpt-6-luna
Complex agentic coding & editorial quality
claude-opus-5-6 or claude-opus-5-5
20% cheaper than claude-opus-4-5 ($4/$20 per 1M)
Must remove temperature, top_p, top_k params
Real-time audio & speech synthesis
gpt-realtime-2.1-mini / gpt-audio-1.5
Direct path off tts-1 and gpt-4o-realtime
Requires re-testing audio latency and voice tuning

For broader infrastructure cost modeling alongside your AI migration, explore the free calculators at the LedgerNorth Calculator Hub.
Frequently Asked Questions
Is GPT-4o shutting down in both ChatGPT and the OpenAI API?
No. GPT-4o was removed from the ChatGPT app on February 13, 2026. The January 14, 2027 deadline applies to the OpenAI API (gpt-4o, gpt-4o-mini, gpt-4.1, and gpt-4.1-mini), while Azure OpenAI extends those core snapshots until April 14, 2027.
What HTTP error appears after an OpenAI or Anthropic model retires?
OpenAI returns HTTP 404 model_not_found for retired model IDs, while Anthropic returns HTTP 404 not_found_error. Set up log alerts for 404 responses from LLM endpoints before January 6 and January 14, 2027, so you catch unmigrated workers immediately.
Can I keep using my existing OpenAI fine-tuned models after December 15, 2026?
Yes, temporarily. OpenAI ended new self-serve fine-tuning jobs on December 15, 2026, but existing fine-tuned deployments continue serving until their underlying base model reaches its shutdown date. Plan evaluation benchmarks against prompted gpt-6-luna or gpt-6.2-sol ahead of retirement.
Why did my function calls fail immediately after switching to GPT-6 Luna?
Because gpt-6-luna enables reasoning by default. In Chat Completions, function calling and temperature are rejected while reasoning is active. Pass reasoning_effort="none" to restore deterministic tool calling, or migrate the request to OpenAI's Responses API.
Sources
OpenAI API Deprecations Documentation
The Tech Bag: AI Models Shutting Down in January 2027
Kizzy Consulting: GPT-4o & GPT-4.1 API Shutdown Guide
Ergini: GPT-4o API Shutdown Overview
Setapp: AI Model Deprecations and Retirements
FlyingCaps: AI Model Shutdowns Dec 2026 - Jan 2027
OpenAI Developer Community: Jan 14, 2027 Shutdown Discussion