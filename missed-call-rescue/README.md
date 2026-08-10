# Missed-Call Text-Back

> Missed calls trigger an instant text-back, a CRM log, and a voicemail transcription — before the caller can dial a competitor.

**Industries:** Home services · Insurance  
**Trigger:** Webhook (from your phone system when a call goes unanswered)

## Problem it solves

62% of missed callers never call back — they dial a competitor. This workflow fires a personalized text-back within 10 seconds of every missed call, logs the call in your CRM, and sends you a voicemail summary so nothing falls through the cracks.

## What it does

1. Receives a missed call notification from your phone system via webhook
2. Looks up the caller's number in the CRM
3. Waits 10 seconds
4. Personalizes the response (uses the contact's first name if known)
5. Sends a text-back to the caller immediately
6. Logs the missed call as a CRM activity note
7. Fetches the voicemail transcription and emails you a summary

## Architecture

```
Missed Call Webhook → Parse → CRM Lookup → Wait 10s → Personalize
  → [Text-Back SMS + CRM Log + Voicemail Transcript] (parallel)
  → Email Summary to Rep
```

## Tools used

| Node | Purpose |
|------|---------|
| Webhook | Receives missed call events |
| HubSpot API | Caller lookup and call logging |
| Twilio | Text-back SMS |
| Gmail | Voicemail summary email to rep |

## Setup

### Phone system integration

This workflow works with any VoIP or phone system that can send webhooks. Common options:

- **JustCall** — Settings → Webhooks → Add missed call webhook
- **OpenPhone** — Integrations → Webhooks → missed_call event  
- **Twilio** — Set your number's "Call comes in" fallback URL to this webhook
- **RingCentral** — Subscriptions API → voicemail/missed_call events

### Credentials to configure

1. **Webhook URL** — activate workflow, copy URL into your phone system
2. **HubSpot** — add your Private App token (`{{ HUBSPOT_PRIVATE_APP_TOKEN }}`)
3. **Twilio** — add credentials and set `{{ YOUR_TWILIO_PHONE_NUMBER }}`
4. **Gmail** — connect Google account via OAuth; set `{{ YOUR_EMAIL }}`
5. **Business details** — update `{{ YOUR_BUSINESS_NAME }}`, `{{ YOUR_PHONE_NUMBER }}`

## Adapting this template

- **No CRM?** Remove the lookup and log nodes — the text-back and email still fire
- **Different voicemail provider?** Replace the "Fetch Voicemail Transcript" node with your provider's API (Fireflies, Otter.ai, or your phone system's built-in transcription)
- **After-hours variant?** Add a schedule check before the text-back to vary the message for calls received outside business hours