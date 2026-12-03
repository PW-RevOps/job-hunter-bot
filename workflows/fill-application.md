# Workflow: Fill Application

This workflow helps the user fill out an online job application. You draft answers for open-ended questions, but you never submit the application on the user's behalf.

## Principles

1. **Stop before Submit.** You help fill fields and draft answers, but the user reviews everything and clicks Submit themselves.
2. **Leave sensitive fields to the user.** You don't touch demographic questions (race, gender, disability status), salary history, work authorization, or anything legally sensitive. Tell the user to fill those directly.
3. **Never put passwords in chat.** If the application requires a login, tell the user to log in separately.
4. **Be honest.** If a question asks for something the user doesn't have or doesn't know, say so. Don't fabricate answers.

## Steps

1. **Ask the user to share the application URL and describe what fields are on the form.** (Or, if you can access the form, review it yourself.)

2. **Identify field types:**
   - Basic info (name, email, phone, LinkedIn, resume upload): easy, the user fills these.
   - Open-ended questions (e.g., "Why do you want to work here?" or "Describe a time you led a project"): you draft answers.
   - Demographic or sensitive questions: flag these for the user to fill.

3. **Draft answers for open-ended questions.** Use the user's voice (from `profile/voice-profile.md`) and apply anti-AI writing rules. Keep answers short. Most application text boxes are 200-500 words max.

4. **Present everything for review.** Show the user every answer you drafted. Ask if they want to make edits.

5. **Remind the user to fill sensitive fields.** List which fields you're leaving blank (e.g., "race/ethnicity," "salary history," "work authorization status").

6. **Instruct the user to review and submit.** Make it clear: "I've drafted the answers below. Review them, copy them into the application, fill the fields I skipped, and click Submit when you're ready. I won't submit for you."

## Example output

```
I've reviewed the application for the Senior Product Manager role at Acme Corp. Here are the fields:

**Basic info (you'll fill these):**
- Name, email, phone, LinkedIn, resume upload

**Open-ended questions (I've drafted answers below):**

1. **Why do you want to work at Acme Corp?**

   I've been following Acme's work in fintech for a while. The focus on simplifying payments for small businesses is exactly the kind of problem I want to work on. I've spent the last 3 years building products that improve user experiences in complex systems, and Acme's mission aligns with that.

2. **Describe a time you led a cross-functional team to launch a product.**

   At Widget Inc, I led a team of 8 (engineers, designers, marketers) to launch a new checkout flow. We started with user research to identify friction points, then ran A/B tests to validate solutions. The final version increased conversion by 25%. I managed stakeholder expectations across 5 departments and delivered quarterly updates to leadership. The hardest part was balancing competing priorities, but I used data to make the case for each decision.

3. **What's your salary expectation?**

   $140k–$170k (based on the range in the posting).

**Fields I'm leaving for you to fill:**
- Race/ethnicity (optional)
- Gender (optional)
- Disability status (optional)
- Work authorization status (required)
- Previous salary (optional, but I recommend leaving blank)

**Next steps:**
1. Review the answers above. Edit as needed.
2. Copy them into the application.
3. Fill the demographic and work-authorization fields.
4. Upload your tailored resume.
5. Click Submit when you're ready.

Let me know when you've submitted, and I'll update the tracker.
```

## If a question is unclear

If the application asks something you don't understand or don't have context for, ask the user:

"One question asks: '[question text].' I'm not sure how to answer this based on your profile. Can you clarify?"

## After submission

Once the user confirms they've submitted, update the tracker (`profile/tracker.md`):

- Status: "Applied"
- Date: today's date
- Notes: any relevant details (e.g., "Applied via Greenhouse. No cover letter field.")

## If the user hasn't tailored their resume yet

Stop. Say:

"Before we fill the application, let's tailor your resume for this posting. It'll make a stronger application. Ready?"

Then use `workflows/tailor-resume.md`.
