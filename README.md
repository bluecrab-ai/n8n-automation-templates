# N8N Automation Templates

Ready-to-import n8n workflows for **insurance agencies**, **home-services businesses**, and **professional-services firms**. Each template is a sanitized replica of a real client build — stripped of credentials and genericized so any business can drop it in and configure it.

Every one of these makes or protects revenue. None of them are back-office busywork.

## Templates

| | Template | What it does | Industries |
|---|---|---|---|
| `WF-01` | [Speed-to-Lead](./speed-to-lead-responder/) | Every new lead gets a text, an email, a CRM record, and an agent alert within seconds of hitting your form. | Insurance · Home services |
| `WF-02` | [Missed-Call Text-Back](./missed-call-rescue/) | Missed calls trigger an instant text-back, a CRM log, and a voicemail transcription — before the caller can dial a competitor. | Home services · Insurance |
| `WF-03` | [Renewal & Retention Engine](./renewal-rescue/) | Policies entering the 90-day window get re-shopped and touched at 90/60/30 days, with a win-back branch if the client goes quiet. | Insurance agencies |
| `WF-04` | [Proposal-to-Payment](./proposal-to-payment/) | Turns a finished sales call into a drafted proposal, e-signature, invoice, and kickoff. You review once, for five minutes. | Professional services |
| `WF-05` | [Customer Win-Back](./customer-win-back/) | Spots customers who've gone quiet, reaches out with a personal check-in that references their history, and escalates if they stay silent. | Professional services |
| `WF-06` | [Content Multiplier](./content-multiplier/) | Slices one recording into clips, a blog post, an email sequence, social posts, and a quiz — publish-ready on every channel. | Professional services |

**Live, animated walkthroughs of all six:** [bluecrabai.com/templates](https://bluecrabai.com/templates)

## How to use

1. Open your n8n instance
2. Go to **Workflows → Import from File** (or paste JSON)
3. Paste the contents of `workflow.json` from any folder
4. Follow the setup steps in that folder's `README.md`
5. Swap every `{{ PLACEHOLDER }}` for your own credentials

All credentials use `{{ PLACEHOLDER }}` syntax. Nothing in this repo contains a real API key, webhook URL, or client record.

## A note on the SMS branches

Several templates send text messages. In the US, texting a lead or customer for anything that carries an offer requires prior express written consent, and rules tighten again on **January 31, 2027**, when a revocation request must apply across all message categories. Each affected template says so in its own README. If you don't have consent captured and stored, delete the Twilio node — every workflow here is designed to still work on the email branch alone.

This is not legal advice. Run your consent language past your own counsel.

## Built by

**Dane Williams** — automation for insurance agencies and professional services.  
[bluecrabai.com](https://bluecrabai.com) · [dane@bluecrabai.com](mailto:dane@bluecrabai.com)
