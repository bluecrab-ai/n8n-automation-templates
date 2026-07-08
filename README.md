# N8N Automation Templates — BlueCrab

Ready-to-import N8N workflows for **insurance agencies**, **consulting firms**, and **online educators**. Each template is a sanitized replica of a real client build — stripped of credentials and genericized for any business to drop in and configure.

## Templates

| Folder | What it does | Industries |
|--------|-------------|------------|
| [`speed-to-lead-responder/`](./speed-to-lead-responder/) | Contacts new leads via SMS + email within seconds of a form submission or ad lead | Insurance, Consulting |
| [`missed-call-rescue/`](./missed-call-rescue/) | Sends a personalized text-back within 10 seconds of a missed call | Insurance, Any service business |
| [`renewal-rescue/`](./renewal-rescue/) | Touches every policy at 90, 60, and 30 days before renewal — automatically | Insurance |
| [`proposal-to-payment/`](./proposal-to-payment/) | Transcribes a sales call, drafts a proposal, and takes it to paid — same day | Consulting, Professional services |
| [`student-rescue/`](./student-rescue/) | Pulls stalled students back into a course with a personal nudge at exactly where they stopped | Online education |
| [`content-multiplier/`](./content-multiplier/) | Turns one recorded session into a blog post, 5 emails, 12 social posts, and 6 clip scripts | Educators, Consultants |

## How to use

1. Open your N8N instance
2. Go to **Workflows → Import**
3. Paste the contents of `workflow.json` from any folder
4. Follow the setup instructions in that folder's `README.md`
5. Swap `{{ PLACEHOLDER }}` values for your own credentials

All credentials use `{{ PLACEHOLDER }}` syntax — nothing in these files contains real API keys or client data.

## Built by

[BlueCrab](https://bluecrabai.com) — automation agency for professional services.  
Questions or want this built for your business: [dane@bluecrabai.com](mailto:dane@bluecrabai.com)