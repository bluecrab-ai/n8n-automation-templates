# Student Rescue

**Industries:** Online education, Coaching, Course creators  
**Trigger:** Schedule (runs daily at 10 AM)

## Problem it solves

Most online courses see 5–15% completion rates. Students don't quit because the content is bad — they quit because no one noticed they were gone. This workflow checks every enrolled student every morning and sends a personal nudge to anyone who's gone quiet for 5 days, naming exactly where they stopped.

## What it does

1. Runs every morning and fetches all enrolled students from your course platform
2. Filters for students who have been inactive for 5+ days but enrolled within the last 90 days and haven't completed the course
3. Finds each student's exact stopping point (module, lesson, timestamp)
4. Sends a personal email referencing their specific lesson — not a generic "come back" message
5. Waits 48 hours and checks if they've logged back in
6. If still inactive, sends a follow-up text with a direct link back to their stopping point

## Architecture

```
Schedule → Fetch Students → Filter Stalled → Find Last Lesson → Build Context
  → Personal Nudge Email → Wait 48h → Check Login → If Still Gone → Rescue Text
```

## Tools used

| Node | Purpose |
|------|---------|
| Schedule Trigger | Runs daily |
| Teachable API | Student and enrollment data |
| Code | Filtering and context building |
| Gmail | Personal nudge email |
| Twilio | Follow-up text message |

## Setup

1. **Course platform** — the template uses Teachable. Replace the API calls with your platform's endpoints:
   - **Thinkific** — `/api/enrollments` with `completed_at: null`
   - **Kajabi** — `/api/kajabi/v1/memberships` 
   - **Circle** — `/api/v1/community_members`
   - **Podia** — `/api/v2/enrollments`
   - Add `{{ TEACHABLE_API_KEY }}` or your equivalent
2. **Gmail** — connect via OAuth
3. **Twilio** — add credentials and phone number (only fires if the student has a phone on file)
4. **Personalize** — update `{{ YOUR_NAME }}`, `{{ YOUR_COURSE_URL }}`, `{{ YOUR_COURSE_NAME }}`

## Adapting this template

- **No phone numbers?** Remove the Twilio node — the email nudge alone typically recovers 20–30% of stalled students
- **Different inactivity window?** Change the 5-day cutoff in the Code node's `cutoff.setDate()` call
- **Multiple courses?** Add a loop to run the filter per course, or filter by course ID in the initial fetch
- **Segment by completion %?** Add conditions in the Code node — students at 80%+ might get a different message than students at 20%