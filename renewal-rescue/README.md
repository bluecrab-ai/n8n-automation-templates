# Renewal & Retention Engine

> Policies entering the 90-day window get re-shopped and touched at 90/60/30 days, with a win-back branch if the client goes quiet.

**Industries:** Insurance agencies  
**Trigger:** Schedule (runs daily at 9 AM)

## Problem it solves

Renewals slip through the cracks when agents are busy — and a 5% retention improvement is usually worth more than every new-business campaign you ran last year. This workflow checks your entire book of business every morning and automatically touches every policy at 90, 60, and 30 days before renewal.

## What it does

1. Runs every morning and pulls all active policies from your CRM
2. Filters them by days until renewal: 90-day, 60-day, 30-day, and 14-day win-back windows
3. **90-day window** — sends a personal email: "here's what we found when we re-shopped your rates"
4. **60-day window** — sends a quick check-in text
5. **30-day window** — creates a high-priority call task on the agent's desk with full context attached
6. **14-day win-back** — sends a final email for policies that haven't responded, with a loyalty offer angle

## Architecture

```
Schedule → Fetch Policies → Filter by Renewal Window
  → [90-day Email | 60-day Text | 30-day Call Task | Win-Back Email] (parallel)
```

## Tools used

| Node | Purpose |
|------|---------|
| Schedule Trigger | Runs daily |
| HubSpot API | Policy/deal fetch and task creation |
| Gmail | 90-day and win-back emails |
| Twilio | 60-day text message |

## Setup

1. **CRM configuration** — the workflow queries HubSpot deals filtered by close date. Update `{{ HUBSPOT_PRIVATE_APP_TOKEN }}` with your token. If you use AgencyZoom, AMS360, or HawkSoft, replace the HubSpot nodes with HTTP Request nodes pointing to your system's API.
2. **Gmail** — connect Google account via OAuth
3. **Twilio** — add credentials and phone number
4. **Personalize** — update `{{ YOUR_NAME }}`, `{{ YOUR_AGENCY }}`, `{{ YOUR_PHONE_NUMBER }}`
5. **Adjust windows** — the Code node filters by ±2 days of each milestone. Widen or narrow as needed.

## Adapting this template

- **Different CRM?** The "Fetch Policies from CRM" node uses a generic HubSpot deal query. Replace with your agency management system's API or a filtered Google Sheets lookup.
- **Add rate re-shopping?** Insert an HTTP Request node after the 90-day split that calls your carrier rating API (EZLynx, TurboRater, etc.) before the email fires.
- **Multiple agents?** Add a lookup step to find the assigned agent per policy and route each email/task to the right person.