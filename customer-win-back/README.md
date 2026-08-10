# Customer Win-Back

> Spots customers who've gone quiet, reaches out with a personal check-in that references their history, and escalates if they stay silent.

**Industries:** Professional services  
**Trigger:** Schedule (runs daily at 10 AM)

## Problem it solves

Customers rarely fire you. They just go quiet, and nobody notices until the revenue is already gone. This workflow checks your book every morning, finds the accounts that have had no contact in 30 days, and sends a check-in that references what they actually bought — so it reads like you remembered them, not like a campaign.

## What it does

1. Runs every morning and pulls active customers from the CRM
2. Filters for anyone with no contact in 30+ days
3. Pulls their purchase history — last item, close date, lifetime value
4. Tiers the account (high-value accounts get a different treatment than standard)
5. Sends a personal check-in email referencing their last purchase, with no pitch
6. Waits 48 hours and checks whether they replied
7. If still silent, sends one follow-up text with a concrete reason to come back

## Architecture

```
Schedule → Fetch Active Customers → Filter Quiet (30d) → Pull Purchase History
  → Build Context → Personal Check-In → Wait 48h → Check For Reply
  → If still quiet → Second Touch + Offer
```

## Tools used

| Node | Purpose |
|------|---------|
| Schedule Trigger | Runs daily |
| HubSpot API | Customer fetch, purchase history, reply check |
| Code | Quiet-window filtering and value tiering |
| Gmail | Personal check-in email |
| Twilio | Second-touch text |

## Setup

1. **HubSpot** — add your Private App token (replace `{{ HUBSPOT_PRIVATE_APP_TOKEN }}`). The search call needs `crm.objects.contacts.read` and `crm.objects.deals.read` scopes.
2. **Gmail** — connect your Google account via OAuth
3. **Twilio** — add credentials and set `{{ YOUR_TWILIO_PHONE_NUMBER }}`
4. **Personalize** — update `{{ YOUR_NAME }}`, `{{ YOUR_COMPANY }}`, `{{ YOUR_CALENDAR_LINK }}`, and `{{ YOUR_WIN_BACK_OFFER }}`
5. **Adjust the window** — the 30-day cutoff lives in the Code node's `cutoff.setDate()` call

## Before you turn on the SMS branch

The text node only fires for customers with a phone on file. Texting an existing customer about their own account is generally treated as a service message rather than marketing, but the moment the message carries an offer it is marketing, and prior express written consent applies. Confirm you have that consent on file, keep the `STOP` language in the message body, and honor opt-outs within the window your carrier registration requires. If you're not sure, delete the Twilio node — the email branch works on its own.

## Adapting this template

- **Different CRM?** Replace the two HubSpot HTTP nodes with your system's API. You need a last-contacted date and a last-purchase field; everything else is derived.
- **No purchase history?** Delete the "Pull Purchase History" node and drop `lastItem` from the email — the check-in still works on days-quiet alone.
- **Different quiet window?** 30 days suits a service business with monthly touchpoints. Lengthen it for annual products, shorten it for high-frequency ones.
- **High-value accounts?** The Code node already tiers on `lifetimeValue`. Route the `high` tier to a CRM task for a human call instead of an automated email — an owner-level account is worth a phone call, not a nudge.
