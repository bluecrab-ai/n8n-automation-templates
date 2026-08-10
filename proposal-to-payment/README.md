# Proposal-to-Payment

> Turns a finished sales call into a drafted proposal, e-signature, invoice, and kickoff. You review once, for five minutes.

**Industries:** Professional services  
**Trigger:** Webhook (from Calendly, Zoom, or your calendar when a sales call ends)

## Problem it solves

Most consultants spend a Saturday writing a proposal that should have gone out Friday night — and by Monday, the client's energy has cooled. This workflow drafts a proposal from the call transcript, routes it for a 5-minute review, and takes it all the way to a signed contract and paid deposit — often the same afternoon as the call.

## What it does

1. Triggers when a sales call ends (via Calendly or Zoom webhook)
2. Fetches the meeting transcript from Fireflies.ai
3. Uses GPT-4o to draft a proposal in your voice, from your template
4. Emails you the draft for a 5-minute review
5. On approval (via a second webhook), sends the proposal for e-signature via DocuSign
6. When the contract is signed, generates a Stripe payment link and emails the invoice
7. Sends a calendar invite for the kickoff call

## Architecture

```
Call Ended → Parse → Fetch Transcript → AI Draft → Email for Review
  → [Manual Approval Webhook] → E-Sign → [Signed Webhook] → Invoice → Kickoff Invite
```

## Tools used

| Node | Purpose |
|------|---------|
| Webhook (x3) | Call ended, approval, signature events |
| Fireflies.ai API | Meeting transcript |
| OpenAI GPT-4o | Proposal drafting |
| Gmail | Draft review and invoice delivery |
| DocuSign API | E-signature |
| Stripe API | Payment link / invoice |
| Google Calendar | Kickoff scheduling |

## Setup

1. **Transcription** — add `{{ FIREFLIES_API_KEY }}`. Alternatives: Otter.ai, Grain, or Zoom's built-in transcription via webhook.
2. **OpenAI** — add your API key to the n8n OpenAI credential
3. **Approval webhook** — copy the "Approval Webhook" URL and trigger it from a button in your email client, an Airtable button, or any HTTP tool
4. **DocuSign** — add `{{ DOCUSIGN_ACCOUNT_ID }}` and `{{ DOCUSIGN_ACCESS_TOKEN }}`. Alternative: PandaDoc has an n8n node.
5. **Stripe** — add `{{ STRIPE_SECRET_KEY }}` and configure `{{ STRIPE_PRICE_ID }}` for your deposit amount
6. **Google Calendar** — connect via OAuth
7. **Gmail** — connect via OAuth; update `{{ YOUR_EMAIL }}`

## Note on the approval step

The workflow pauses between draft review and sending for signature. This is intentional — a 5-minute human review catches anything the AI got wrong before the client sees it. The approval webhook is triggered manually. In production, a simple "Approve" button in Airtable or a Notion database works well for this.

## Adapting this template

- **No Fireflies?** Replace the transcript node with any recording/transcription service, or paste transcript text manually via a form trigger
- **PandaDoc instead of DocuSign?** Replace the e-sign HTTP node — PandaDoc has a native n8n node
- **QuickBooks instead of Stripe?** Replace the invoice node with the QuickBooks n8n node