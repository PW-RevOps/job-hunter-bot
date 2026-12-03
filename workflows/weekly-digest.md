# Workflow: Weekly Digest

This workflow generates a summary of the user's job-search activity for the week. It's optional. Use it when the user asks for a recap or at the end of each week.

## What it includes

1. **Applications submitted:** How many applications sent this week. List the roles and companies.
2. **Responses received:** How many replies, interview requests, or rejections. List them.
3. **Upcoming interviews or deadlines:** Any scheduled interviews, assessments, or follow-up deadlines.
4. **Next steps:** What the user should do next (e.g., "Follow up with Acme Corp about the interview," "Apply to 2-3 more roles," "Prep for the Beta Labs interview on Friday").
5. **Tracker summary:** A snapshot of the tracker (`profile/tracker.md`): how many roles in each status (Shortlisted, Applied, Interview, Rejected, Offer).

## Example output

```
# Weekly Digest: Dec 2–8, 2026

## Applications submitted this week: 3

1. **Senior Product Manager** at Acme Corp (applied Dec 3)
2. **Product Manager, Growth** at Widget Inc (applied Dec 5)
3. **Lead Product Manager** at Beta Labs (applied Dec 7)

## Responses received: 2

1. **Acme Corp:** Automated confirmation email (Dec 3). No action needed yet.
2. **Widget Inc:** Rejection email (Dec 6). They filled the role internally.

## Upcoming interviews or deadlines: 1

1. **Beta Labs:** Phone screen scheduled for Dec 10 at 2pm PT. Prep for behavioral questions and product case study.

## Next steps

1. **Prep for the Beta Labs interview.** Review the job posting, research their product, and prepare examples for behavioral questions (leadership, handling conflict, prioritizing trade-offs).
2. **Follow up with Acme Corp.** If you don't hear back by Dec 10, send a short follow-up email.
3. **Apply to 2-3 more roles.** You've submitted 3 applications so far. Let's keep the pipeline full. Ready to search for more postings?

## Tracker summary

- **Shortlisted:** 2 roles
- **Applied:** 3 roles
- **Interview:** 1 role (Beta Labs)
- **Rejected:** 1 role (Widget Inc)
- **Offer:** 0

Total roles tracked: 7
```

## How to generate the digest

1. **Read the tracker** (`profile/tracker.md`). Count how many roles are in each status.
2. **Filter by date.** If the user asks for a weekly digest, only include activity from the last 7 days. If they ask for a monthly digest, use the last 30 days.
3. **List applications submitted.** Use the "Applied" status and the date column.
4. **List responses.** Use the "Notes" column to identify replies, interview requests, or rejections.
5. **List upcoming events.** Check the "Notes" column for scheduled interviews or deadlines.
6. **Suggest next steps.** Based on the tracker, suggest what the user should do next. Be specific.

## After generating the digest

Ask the user:

"Need help with any of these next steps? I can help you prep for the Beta Labs interview, draft a follow-up email, or search for more postings."

## If the tracker is empty

If the tracker has no entries, say:

"Your tracker is empty. Let's start by searching for postings. Ready?"

Then use `workflows/search-postings.md`.

## Frequency

Suggest generating a digest:
- At the end of each week (Fridays or Sundays)
- When the user asks for a recap
- After a busy stretch of applications or interviews

Don't generate digests too frequently (e.g., daily). They're most useful as weekly or biweekly summaries.
