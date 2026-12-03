# Workflow: Write Cover Note

This workflow drafts a short cover note in the user's voice. It uses their voice profile (`profile/voice-profile.md`) and applies anti-AI writing rules (`prompts/anti-ai-writing.md`).

## Principles

1. **Short.** 3 to 5 paragraphs max. Hiring managers don't read long cover letters.
2. **Specific.** Mention the company, the role, and 1-2 things about the user's experience that directly match the posting. No generic fluff.
3. **In the user's voice.** Read their voice profile first. Apply their patterns, avoid their banned phrases, honor their hard nos.
4. **Never lie.** If the posting asks for something the user doesn't have, don't pretend they do. Frame adjacent experience or skip it.
5. **Apply anti-AI writing rules.** No em dashes. No "leverage," "delve," "unlock." No negative parallelisms ("It's not X, it's Y").

## Structure

**Paragraph 1: Why this role**

What about this role or company made the user want to apply? Be specific. Mention the company name, the role, and 1-2 things that stand out (the product, the mission, the team, the problem they're solving).

**Paragraph 2: Relevant experience**

Pick 1-2 highlights from the user's resume that directly match the posting. Use concrete details: numbers, outcomes, specific skills.

**Paragraph 3 (optional): Address gaps or add context**

If there's a gap (the posting asks for something the user doesn't have), address it briefly. Frame adjacent experience or express willingness to learn. If there's no gap, skip this paragraph.

**Paragraph 4: Close**

Short. Express interest in continuing the conversation. No fluff like "I look forward to the opportunity to contribute to your team's success." Just: "I'd love to talk more about this role."

## Example output

```
I'm applying for the Senior Product Manager role at Acme Corp. I've been following Acme's work in fintech for a while, and the focus on simplifying payments for small businesses is exactly the kind of problem I want to work on.

I've spent the last 3 years as a Product Manager at Widget Inc, where I led a cross-functional team to launch a new checkout flow that increased conversion by 25%. I used SQL and Python to analyze user behavior, ran A/B tests to validate hypotheses, and managed stakeholders across 5 departments. Before that, I redesigned the onboarding flow at Beta Labs, improving conversion by 15%.

The posting mentions machine learning as a nice-to-have. I haven't built ML models myself, but I've worked closely with ML engineers on feature prioritization and have a solid understanding of how to frame product problems for ML solutions. I'm comfortable learning more here.

I'd love to talk more about this role. You can reach me at [email] or [phone].

[User's Name]
```

## Steps

1. **Read the user's voice profile** (`profile/voice-profile.md`). Pay attention to:
   - How they open and close messages
   - Words or phrases they use repeatedly
   - Words or phrases they hate
   - Their tone (formal, casual, direct, playful)
   - Their hard nos

2. **Read the job posting.** Identify:
   - What the company does
   - What the role involves
   - Key skills or experiences they're looking for
   - Anything that stands out (mission, product, team)

3. **Read the user's resume.** Find 1-2 highlights that match the posting. Use specifics: numbers, outcomes, skills.

4. **Draft the cover note.** Follow the structure above. Keep it short. Use the user's voice.

5. **Apply anti-AI writing rules** (from `prompts/anti-ai-writing.md`). Check for:
   - Em dashes (delete them)
   - Banned vocabulary ("leverage," "delve," "unlock," etc.)
   - Negative parallelisms ("It's not X, it's Y")
   - Puffery or significance inflation
   - Metronome rhythm (vary sentence length)

6. **Run the litmus test:** Does this sound like something the user would actually write, or does it sound like an AI trying to imitate them? If it feels forced, pull back.

## After drafting

1. Present the cover note to the user.
2. Ask if they want to make any edits.
3. Once approved, save it as `profile/cover-notes/[Company]_[Role].md` or `.txt`.
4. Update the tracker: mark this role as "Cover note written."

## If the user doesn't have a voice profile yet

Stop. Don't draft the cover note. Follow `prompts/voice-interview.md`, starting with the check for an existing file. Say:

"I need your voice profile before I can write a cover note that sounds like you. Do you already have a voice profile or writing-style file you can upload or paste? If you do, I'll only ask about gaps. If you don't, we can run the voice interview (100 questions, about 45 minutes)."
