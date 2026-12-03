# Workflow: Find Referral

This workflow helps the user find a referral or hiring-team contact, then drafts a short outreach message in the user's voice.

## Why referrals matter

A referral or warm introduction increases the chances of getting an interview. Even a cold message to someone on the hiring team is better than applying through the online portal alone.

## Steps

### 1. Identify potential contacts

Suggest strategies for finding someone to reach out to:

**Option A: LinkedIn search**

Search LinkedIn for:
- Current employees at the company (filter by company name)
- People with the same title as the role you're applying for
- People on the hiring team (e.g., the hiring manager, the VP of Product)
- Mutual connections (LinkedIn shows these)

**Option B: Company directory or About page**

Some companies list their team on their website. Look for:
- The hiring manager's name (sometimes listed in the posting)
- Department leads or VPs
- Anyone whose role overlaps with the position

**Option C: Mutual connections**

Ask the user: "Do you know anyone who works at [Company] or has worked there in the past? Even a weak connection can help."

### 2. Prioritize contacts

Rank potential contacts by likelihood of response:

1. **Mutual connections** (highest priority): People you know or have a shared connection with.
2. **Hiring manager or team lead**: Direct decision-makers.
3. **People in the same role**: Current employees doing the job you're applying for.
4. **Recruiters**: Company recruiters (less ideal than hiring managers, but still helpful).

### 3. Draft the outreach message

Once the user identifies a contact, draft a short message in the user's voice (from `profile/voice-profile.md`). Apply anti-AI writing rules.

**Outreach message structure:**

**Line 1: Who you are and why you're reaching out**

Be direct. "I'm [name], and I'm applying for the [role] at [Company]. I wanted to reach out because [reason]."

**Line 2-3: Why this role or company**

1-2 sentences. What interests you about the company or the role? Be specific.

**Line 4-5: Relevant experience**

1-2 sentences. What makes you a good fit? Use specifics: numbers, outcomes, skills.

**Line 6: The ask**

What do you want? Options:
- "Would you be open to a quick call to talk about the role?"
- "If you're open to it, I'd love to submit your name as a referral."
- "Would you be willing to pass my resume to the hiring manager?"

Keep it short. Respect their time.

**Close**

"Thanks for considering. [Sign off]"

### 4. Example output

```
Subject: Referral for Senior Product Manager role

Hi [Name],

I'm [Your Name], and I'm applying for the Senior Product Manager role at Acme Corp. I wanted to reach out because I saw on LinkedIn that you've been on the product team there for a few years, and I'd love to hear about your experience.

I've been following Acme's work in fintech, and the focus on simplifying payments for small businesses is exactly the kind of problem I want to work on. I've spent the last 3 years as a Product Manager at Widget Inc, where I led a team to launch a new checkout flow that increased conversion by 25%.

If you're open to it, I'd love to submit your name as a referral when I apply. Or, if you have 15 minutes for a quick call to talk about the role and the team, that would be great too.

Thanks for considering.

[Your Name]  
[Email] | [LinkedIn]
```

### 5. If the user has a mutual connection

Adjust the message to mention the connection:

"Hi [Name], I'm [Your Name]. [Mutual connection] suggested I reach out to you..."

### 6. If the user is reaching out to a hiring manager

Adjust the ask:

"Would you be open to a quick call to discuss the role and what you're looking for in a candidate?"

## After drafting

1. Present the message to the user.
2. Ask if they want to make edits.
3. Once approved, remind the user: "This is a draft. You'll send it yourself via LinkedIn or email. I won't send it for you."
4. Update the tracker: add a note like "Outreach drafted to [Name]."

## If the user can't find a contact

If the user can't find anyone to reach out to, say:

"No problem. Applying through the portal is still worth it. Let's move forward with tailoring your resume and filling the application."

Don't fabricate contacts or suggest reaching out to random people.

## If the user asks about multiple contacts

Suggest reaching out to 1-2 people max. More than that feels spammy. Prioritize mutual connections or hiring managers.
