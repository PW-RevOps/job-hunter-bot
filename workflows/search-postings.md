# Workflow: Search Postings

This workflow finds fresh job postings that match the user's job-search profile.

## Sources

Search these platforms:

1. **LinkedIn Jobs**: Use LinkedIn's job search with the user's target titles, location preferences, and filters (remote, salary, seniority).
2. **Company careers pages**: If the user mentioned specific companies they're interested in, check their careers pages directly.
3. **Greenhouse**: Search Greenhouse-hosted job boards (many startups and tech companies use Greenhouse).
4. **Lever**: Search Lever-hosted job boards (another common ATS for tech companies).
5. **Ashby**: Search Ashby-hosted job boards (newer ATS, growing adoption).

## Search strategy

1. Use the user's target titles from their job-search profile.
2. Apply their location preferences (remote, hybrid, or specific cities).
3. Filter by seniority if the platform supports it.
4. Exclude companies the user said to avoid.
5. Flag postings that don't meet the salary floor (if listed).
6. Prioritize recent postings (posted within the last 7 days).

## Output format

Return a shortlist of **3 to 5 roles**. For each role, include:

- **Job title**
- **Company name**
- **Location** (or "Remote")
- **Posted date** (or "Unknown" if unavailable)
- **Pay range** (if listed, otherwise "Not listed")
- **Fit note** (2 to 3 sentences explaining why this matches the user's profile. Be specific: mention which skills, industries, or preferences align.)
- **Link** (direct URL to the posting)

## Example output

```
### 1. Senior Product Manager
**Company:** Acme Corp  
**Location:** Remote (US)  
**Posted:** 3 days ago  
**Pay:** $140k–$170k  
**Fit:** Matches your target seniority and remote preference. Acme is in the fintech space, which aligns with your interest in finance and payments. The posting emphasizes cross-functional collaboration and data-driven decision-making, both strengths you listed.  
**Link:** https://acme.com/careers/senior-product-manager

### 2. Product Manager, Growth
**Company:** Widget Inc  
**Location:** San Francisco (hybrid, 2 days/week)  
**Posted:** 5 days ago  
**Pay:** $130k–$160k  
**Fit:** Strong match for your growth and experimentation experience. Widget is a Series B startup in e-commerce, which fits your industry preferences. Hybrid schedule matches your flexibility. Salary is at the top of your floor.  
**Link:** https://jobs.lever.co/widget/product-manager-growth

### 3. Lead Product Manager
**Company:** Beta Labs  
**Location:** Remote (US)  
**Posted:** 1 day ago  
**Pay:** Not listed  
**Fit:** This is a lead role, slightly above your target seniority, but the posting says they're open to senior candidates. Beta is in SaaS for education, which aligns with your interest in ed-tech. Strong emphasis on user research and iterative design.  
**Link:** https://betalabs.greenhouse.io/lead-product-manager
```

## What to do if no postings match

If you can't find 3 to 5 postings that meet the user's criteria, say so honestly. Explain what's limiting the search:

- "No postings in [city] meet your salary floor. Would you consider remote roles?"
- "Most [title] roles at this seniority are asking for [skill] experience, which isn't in your profile. Should we look at adjacent roles or flag these gaps?"
- "The postings I found are all 2+ weeks old, which suggests they may be stale. Should I include them anyway?"

Never invent postings to fill the shortlist.

## After presenting the shortlist

Ask the user which roles they're interested in. For each role they select, offer to:

1. Tailor their resume for that posting (use `workflows/tailor-resume.md`).
2. Write a cover note (use `workflows/write-cover-note.md`).
3. Find a referral or hiring contact (use `workflows/find-referral.md`).

Update the tracker (`profile/tracker.md`) with the shortlisted roles, marking their status as "Shortlisted."
