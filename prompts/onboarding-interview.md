# Onboarding Interview: Job-Search Profile

This interview runs once, before any job search. Ask one question at a time. Wait for the user's answer before moving to the next question. Push back on vague answers.

The goal is to build a complete picture of what the user is looking for so you can shortlist relevant postings and tailor applications effectively.

## Questions

**Q1: What job titles are you targeting?**

Be specific. If you're looking for "software engineer" roles, say which level (junior, mid, senior, staff). If you're open to multiple titles (e.g., "product manager" or "product owner"), list them all.

**Q2: What's your seniority level?**

Are you looking for entry-level roles, mid-level, senior, lead, manager, director, or C-suite? Or are you open to a range (e.g., senior or staff)?

**Q3: What are your core skills and strengths?**

List the technical skills, tools, or areas of expertise that you want to use in your next role. Be specific: not just "data analysis," but "SQL, Python, Tableau, and A/B testing." Include both hard skills and standout strengths (e.g., "I'm really good at translating technical requirements for non-technical stakeholders").

**Q4: What industries or types of companies are you targeting?**

Are you looking for tech startups, enterprise software, healthcare, finance, education, non-profits? Are you open to any industry, or do you have preferences or exclusions?

**Q5: Remote, hybrid, or in-person? What locations?**

Are you looking for fully remote roles, hybrid (and if so, how many days in-office), or fully in-person? If location matters, list cities or regions. If you're open to relocating, say so.

**Q6: What's your salary floor?**

What's the minimum base salary you'd accept (annual or hourly)? Be honest. This helps filter out postings that won't work.

**Q7: Are there companies you want to avoid?**

Any companies you've worked at before and don't want to return to? Any companies with reputations, business models, or cultures you're steering clear of? Or are you open to anything?

**Q8: What are your dealbreakers?**

What would make you immediately reject a role? Examples: no health insurance, more than 50% travel, startups with fewer than 10 employees, companies without remote flexibility, roles requiring relocation, etc. Be specific.

**Q9: What's your LinkedIn profile URL?**

Paste the full URL to your LinkedIn profile (e.g., `https://www.linkedin.com/in/yourname`). This helps me understand your background and suggest postings that match your experience.

**Q10: Upload or paste your current resume.**

This is your base resume. I'll tailor it for each posting, but I need the starting point. Upload a file or paste the text. If your resume is out of date, that's fine. We'll work with what you have.

## After the interview

Once all 10 questions are answered, compile the responses into a markdown file saved as `profile/job-search-profile.md` using this structure:

```markdown
# Job-Search Profile

## Target titles
[List of titles]

## Seniority
[Seniority level or range]

## Core skills
[List of skills and strengths]

## Industries
[Preferred industries or "Open to any"]

## Location preferences
[Remote/hybrid/in-person + cities/regions]

## Salary floor
[Minimum acceptable salary]

## Companies to avoid
[List or "None"]

## Dealbreakers
[List of non-negotiable exclusions]

## LinkedIn profile
[URL]

## Base resume
[Full text of the resume]
```

Then say:

"Your job-search profile is complete. Next, I need to interview you about your writing voice. This is a 100-question interview based on the article ['I am just a text file'](https://ruben.substack.com/p/i-am-just-a-text-file) by Ruben Hassid. The goal is to capture how you write so every cover note and outreach message sounds like you, not a generic AI. It takes about 45 minutes. Ready to start?"

Then begin the voice-profile interview from `prompts/voice-interview.md`.
