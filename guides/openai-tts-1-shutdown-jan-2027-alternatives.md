---
title: "OpenAI tts-1 Shutdown Jan 6, 2027: Pricing & Best Alternatives"
description: "OpenAI shuts down tts-1, tts-1-hd, and gpt-4o-mini-tts on Jan 6, 2027. Compare Realtime API traps, Deepgram, ElevenLabs, and Gemini TTS migration code."
tags: ["openai", "tts", "elevenlabs", "deepgram"]
canonical_url: "https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/openai-tts-1-shutdown-jan-2027-alternatives.md"
published: true
---

*Disclosure: AI-assisted research verified against official OpenAI docs and provider pricing pages as of January 2027. This guide contains affiliate links.*

**Quick Answer (TL;DR):** On **January 6, 2027**, OpenAI shuts down `tts-1`, `tts-1-hd`, and `gpt-4o-mini-tts` (announced October 1, 2026). Its successor, **`gpt-realtime-2.1-mini`**, cannot run on `/v1/audio/speech` and does not guarantee verbatim reading. For drop-in HTTP TTS, use **Deepgram Aura (`$15`/1M chars)**, **Azure Neural (`$15`/1M)**, **Gemini 3.8 Flash-Lite TTS (`~$11`/1M est.)**, or **ElevenLabs Flash (`$40`/1M)**.

*Verified: January 2, 2027.*

## Why is OpenAI shutting down `tts-1` on January 6, 2027?

OpenAI confirmed on its [official Deprecations page](https://developers.openai.com/api/docs/deprecations) and [Text to Speech guide](https://developers.openai.com/api/docs/guides/text-to-speech) that `tts-1`, `tts-1-hd`, and `gpt-4o-mini-tts` (plus `gpt-4o-mini-tts-2025-03-20` snapshots) retire on **January 6, 2027**, following an October 1, 2026 notice.

OpenAI names `gpt-realtime-2.1-mini` as the replacement, running solely on the session-based **Realtime API**. In the [OpenAI Developer Community thread](https://community.openai.com/t/tts-shutdown-email-tts-1-gpt-4o-mini-tts-jan-6-2027-isnt-on-the-deprecations-page/1402731), OpenAI Support confirmed two breaking changes: callers must send `input_text` then `response.create` over Realtime sessions, and conversational models are not guaranteed to read scripts verbatim. Even `gpt-audio-1.5` over `/v1/chat/completions` can paraphrase input text.

## How much does `gpt-realtime-2.1-mini` cost vs old `tts-1`?

Old `tts-1` billed `$15.00`/1M characters, and `gpt-4o-mini-tts` billed `$0.60`/1M text input plus `$12.00`/1M audio output. **`gpt-realtime-2.1-mini`** raises audio output to **`$20.00`/1M tokens**, a 67% output jump before session overhead.

Per [OpenAI API Pricing](https://developers.openai.com/api/docs/pricing) and [Layer3 Labs](https://www.layer3labs.io/guides/openai-realtime-api-pricing):

- **Audio output:** `$20.00`/1M tokens (~`1,200` tokens/min, roughly **`$0.024`/min** spoken).
- **Audio input:** `$10.00`/1M tokens (`$0.30`/1M cached).
- **Text input / output:** `$0.60`/1M in (`$0.06` cached) and `$2.40`/1M out.

Moving simple article-to-audio or IVR jobs to Realtime adds WebSocket complexity and higher per-minute cost while losing exact-text reliability.

## How do OpenAI TTS alternatives compare in January 2027?

**Deepgram Aura**, **Azure Neural TTS**, **Amazon Polly**, **Gemini 3.8 Flash-Lite TTS**, and **ElevenLabs** all preserve stateless HTTP request-response APIs. Prices verified from [Deepgram](https://deepgram.com/blog/best-text-to-speech-apis-2027), [ElevenLabs](https://elevenlabs.io/pricing/api), [Locus Pro](https://paywithlocus.com/guides/elevenlabs-api-pricing) (Dec 26, 2026), [Cartesia](https://www.cartesia.ai/learn/elevenlabs-pricing), and [SpeechifyAI](https://speechify.ai/blog/tts-api-pricing-at-volume-2026):

| Provider / Model | Rate (Jan 2027) | 10M Chars | Free Tier | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **OpenAI `tts-1` (retiring)** | `$15`/1M chars | `$150` | None | Retires Jan 6, 2027 |
| **OpenAI `gpt-realtime-2.1-mini`** | `$20`/1M audio-out | ~`$0.024`/min | None | Two-way voice agents |
| **Deepgram Aura** | `$15`/1M chars | `$150` | `$200` credit | Cheapest `tts-1` swap |
| **Deepgram Aura-2** | `$30`/1M chars | `$300` | `$200` credit | Natural, low-latency |
| **Gemini 3.8 Flash-Lite TTS** | `$1` in / `$12` out | ~`$110` est. | Rate-limited | Lowest token cost |
| **Gemini 3.8 Flash TTS** | `$1` in / `$18` out | ~`$165` est. | Rate-limited | Google Cloud stacks |
| **Azure Neural TTS** | `$15`/1M chars | `$150` | `0.5M`/mo F0 | Enterprise SLAs |
| **Amazon Polly Neural / Gen** | `$16` / `$30` per 1M | `$160` / `$300` | `1M`/mo (12 mo) | AWS-native apps |
| **SpeechifyAI Simba 3.2** | `$10`/mo + `$10`/1M | `$91` | `500K`/mo | Budget narration |
| **Cartesia Sonic 3.6** | `$299`/mo + `$38`/1M | `$375` | `20K` credits/mo | Fast voice UI |
| **ElevenLabs Flash / Turbo** | `$40`/1M chars | `$400` | `10K`/mo | ~75-100ms expressive |
| **ElevenLabs v4 / v3 / Multi** | `$80`/1M chars | `$800` | `10K`/mo | Audiobooks, 90+ langs |

*Note: Google doubled Gemini 3.8 TTS rates on January 1, 2027 (Flash rose from `$9` to `$18`/1M audio-out; Flash-Lite from `$6` to `$12`/1M, 25 tokens/sec).*

## How do you migrate off `tts-1` before January 6, 2027?

Audit every retiring model ID, then point your HTTP client to a stateless REST provider like **Deepgram Aura** (`$0.015`/1K chars) or **ElevenLabs Flash** (`$0.04`/1K chars).

Step 1: Find hardcoded retiring IDs across repos and CI configs:

```bash
grep -rnE "tts-1|tts-1-hd|gpt-4o-mini-tts|audio/speech" . \
  --exclude-dir=node_modules --exclude-dir=.git
```

Step 2: Swap OpenAI's call for a drop-in Deepgram REST request (use `aura-asteria-en` to match `$15`/1M):

```python
import os
import requests

def synthesize_speech(text: str, out_path: str = "output.mp3") -> None:
    url = "https://api.deepgram.com/v1/speak?model=aura-2-asteria-en"
    headers = {
        "Authorization": f"Token {os.environ['DEEPGRAM_API_KEY']}",
        "Content-Type": "application/json",
    }
    resp = requests.post(url, headers=headers, json={"text": text}, timeout=30)
    resp.raise_for_status()
    with open(out_path, "wb") as f:
        f.write(resp.content)
```

Step 3: For webhook-driven workflows, route fallback TTS requests and Slack deprecation alerts through [Make](https://www.make.com/en/register?pc=autopilothub) (partner link) so 404/410 errors fail over automatically.

## Which 3 technical edge cases break TTS migrations?

Cutover bugs usually come from non-verbatim dialogue models, per-request character caps, and idle session billing. Handle all three before shipping.

### 1. Non-verbatim reading in `gpt-realtime-2.1-mini`
Conversational models paraphrase disclaimers or skip sentences. **Fix:** Keep IVR prompts, audiobooks, and compliance audio on dedicated TTS APIs (Deepgram, Azure, Polly, ElevenLabs, or Gemini TTS), or prerecord fixed clips.

### 2. Per-request character limits
ElevenLabs caps requests at `5,000` chars (v3), `10,000` (Multilingual v2), and `40,000` (Flash/Turbo) ([Locus Pro](https://paywithlocus.com/guides/elevenlabs-api-pricing)). **Fix:** Chunk long scripts at sentence boundaries under `4,500` chars and concatenate segments via `ffmpeg`.

### 3. Idle silence and concurrency burst fees
OpenAI Realtime bills streamed silence as input (`$10`/1M tokens on mini), while ElevenLabs bills `$0.16`/min bursts above concurrency limits (`4` Free to `40` Business). **Fix:** Enforce aggressive VAD hangup timeouts and queue TTS workers.

## When should you move to Realtime API vs another TTS vendor?

- **Deepgram Aura / Aura-2:** Best drop-in HTTP replacement matching `$15`/1M pricing (Aura) with `$200` free credit.
- **Gemini 3.8 Flash-Lite TTS:** Lowest estimated post-Jan 1 token cost (`~$11`/1M chars) on Google stacks.
- **ElevenLabs Flash / v4:** Best voice cloning and 90+ language quality at `$40`-`$80`/1M chars.
- **OpenAI `gpt-realtime-2.1-mini`:** Only for interactive two-way voice agents where latency beats verbatim accuracy.

## Frequently Asked Questions

### Will OpenAI `/v1/audio/speech` return errors after January 6, 2027?
Calls using `tts-1`, `tts-1-hd`, or `gpt-4o-mini-tts` (including `2025-03-20` snapshots) stop working on January 6, 2027 per OpenAI's deprecations page. OpenAI directs teams to `gpt-realtime-2.1-mini` on the Realtime API instead of `/v1/audio/speech`.

### Can `gpt-realtime-2.1-mini` read fixed scripts verbatim reliably?
No guarantee exists. OpenAI Support cautioned developers in late 2026 that Realtime models are conversational and may alter wording. Check generated transcripts against source scripts or use a dedicated TTS API for exact narration.

### Which TTS API matches OpenAI `tts-1` pricing at `$15` per 1M characters?
Deepgram Aura and Azure Neural TTS (East US) both cost `$15` per 1M characters pay-as-you-go. Amazon Polly Neural costs `$16`/1M, and Gemini 3.8 Flash-Lite TTS estimates around `$11`/1M chars at January 2027 token rates.

### Is `whisper-1` shutting down on the same date as `tts-1`?
No. OpenAI shuts down `tts-1`, `tts-1-hd`, and `gpt-4o-mini-tts` on **January 6, 2027**, whereas `whisper-1`, `gpt-4o-transcribe`, and `/v1/audio/translations` retire on **February 26, 2027**. Plan separate migrations for TTS and transcription.

## Related Migration & Pricing Guides

- [OpenAI Deprecated Models Migration 2027 (GPT-4o & GPT-4.1)](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/openai-deprecated-models-migration-2027.md)
- [Gemini API Price Hike Jan 2027 Migration Guide](https://github.com/DeshuGoyel/autopilot-hub/blob/main/guides/gemini-api-price-hike-jan-2027-migration.md)
- [Autopilot Hub Free Calculators & Guides](https://deshugoyel.github.io/autopilot-hub/)