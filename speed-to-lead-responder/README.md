# Speed-to-Lead

> Every new lead gets a text, an email, a CRM record, and an agent alert within seconds of hitting your form.

**Industries:** Insurance · Home services  
**Trigger:** Webhook (web form, Facebook Lead Ad, or quote request)

## Problem it solves

The average business takes 47 hours to respond to a new lead. By then, they've already called a competitor. This workflow contacts every new lead within seconds — by SMS, email, and rep notification — without anyone touching their phone.

## What it does

1. Receives a new lead from a web form, Facebook ad, or quote tool via webhook
2. Checks the CRM to determine if the contact already exists
3. Creates a new contact record or updates an existing one
4. Waits 30 seconds
5. Sends a personalized SMS to the lead
6. Sends a follow-up email with a calendar link
7. Pings the sales rep in Slack with the lead's details

## Architecture

```
Webhook → Normalize Data → CRM Lookup → Create/Update Contact
  → Wait 30s → [SMS + Email + Slack] (parallel)
```

## Tools used

| Node | Purpose |
|------|---------|
| Webhook | Receives form/ad submissions |
| HubSpot API | Contact lookup and creation |
| Twilio | SMS to lead |
| Gmail | Email to lead |
| Slack | Rep notification |

## Setup

1. **Webhook URL** — activate the workflow and copy the webhook URL into your form, ad platform, or quote tool
2. **HubSpot** — add your Private App token (replace `{{ HUBSPOT_PRIVATE_APP_TOKEN }}`)
3. **Twilio** — add your Twilio credentials and replace `{{ YOUR_TWILIO_PHONE_NUMBER }}`
4. **Gmail** — connect your Google account via OAuth
5. **Slack** — connect your workspace and set `{{ SLACK_LEADS_CHANNEL_ID }}`
6. **Personalize** — update `{{ YOUR_CALENDAR_LINK }}`, `{{ YOUR_NAME }}`, `{{ YOUR_COMPANY }}`

## Adapting this template

- **Different CRM?** Replace the HubSpot HTTP nodes with your CRM's n8n node or API
- **No SMS?** Remove the Twilio node and adjust the parallel block
- **Facebook Lead Ads?** Use the n8n Facebook Trigger node instead of the webhook