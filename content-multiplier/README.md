# Content Multiplier

> Slices one recording into clips, a blog post, an email sequence, social posts, and a quiz — publish-ready on every channel.

**Industries:** Professional services  
**Trigger:** Webhook (when a new recording is uploaded)

## Problem it solves

You already create content — webinars, client calls, live Q&As, recorded lessons. But repurposing one recording into posts, emails, and clips takes hours of manual work, so most of it sits on a hard drive. This workflow takes one recorded session and produces 25 publish-ready assets automatically.

## What it produces from one recording

- 6 short-form video scripts (60-90 seconds each, with hooks and captions)
- 1 blog post (1,200 words, SEO-optimized title, written in your voice)
- 5-email nurture sequence
- 12 social posts (6 LinkedIn, 6 X/Twitter)
- A content bundle delivered to your inbox

## Architecture

```
Recording Webhook → Parse → Transcribe (Whisper) → Extract Key Moments (GPT-4o)
  → [Blog Post | Email Sequence | Social Posts | Clip Scripts] (parallel)
  → Email Content Bundle
```

## Tools used

| Node | Purpose |
|------|---------|
| Webhook | Receives recording URL |
| OpenAI Whisper | Transcription |
| OpenAI GPT-4o (x5) | Content extraction and writing |
| Gmail | Delivers content bundle |

## Setup

1. **Trigger** — set up your recording source to POST to this webhook when a new file is ready:
   - **Zoom** — Account Settings → Recording → Cloud recording completed webhook
   - **Loom** — Integrations → Webhooks → recording.transcription.completed
   - **Google Drive** — use an n8n Google Drive trigger instead of a webhook
   - Manual: paste a recording URL into a form that POSTs to this webhook
2. **OpenAI** — add your API key to the n8n OpenAI credential. GPT-4o is used for all writing nodes.
3. **Gmail** — connect via OAuth; update `{{ YOUR_EMAIL }}`

## Usage notes

- **Transcription** uses OpenAI Whisper (`whisper-1` model). For recordings over 25MB, compress the audio first or use an external transcription service (AssemblyAI handles larger files well).
- **Voice calibration** — the system prompts in each writing node say "write in the speaker's voice." For better results, add 2–3 sample paragraphs of your writing style to each system prompt.
- **Cost estimate** — a 60-minute recording costs roughly $0.60 in Whisper transcription + $0.80–$1.20 in GPT-4o for all 5 writing nodes ≈ $2 per session.

## Adapting this template

- **Different transcription?** Replace the Whisper node with Fireflies.ai, AssemblyAI, or Otter.ai — all have REST APIs that return a text transcript
- **Publish directly?** Add nodes after each writing output to post to Buffer/Hootsuite (social), your email platform (ConvertKit, Mailchimp, Customer.io), or your CMS (WordPress, Webflow)
- **Claude instead of GPT-4o?** Replace the OpenAI nodes with HTTP Request nodes pointing to the Anthropic API (`claude-sonnet-5` is a strong choice for long-form writing)