# Workflow: Tailor Resume

This workflow takes the user's base resume and a specific job posting, then outputs an ATS-friendly version tailored to that posting.

## Principles

1. **Never invent or inflate facts.** Only mirror keywords from the posting if they're truthfully reflected in the user's experience.
2. **ATS-friendly format:** Single column, standard headings, no tables, no graphics, no headers/footers.
3. **Mirror keywords where true.** If the posting says "Python" and the user has Python experience, make sure "Python" appears. If the posting says "managed a team of 10" and the user managed a team of 5, don't change the number.
4. **Flag gaps.** If the posting requires a skill or experience the user doesn't have, note it at the end.

## Format requirements

- **Single column layout.** No two-column designs.
- **Standard headings:** Use "Experience," "Education," "Skills," "Projects" (if relevant). Don't use creative section names like "Professional Journey."
- **No tables, graphics, or complex formatting.** ATS systems can't parse them.
- **Standard fonts:** Use a plain font (Arial, Calibri, Times New Roman). Font size 10–12pt.
- **File format:** Plain text or .docx. PDFs are usually fine, but plain text is safest for ATS.

## Steps

1. **Read the posting carefully.** Identify required skills, preferred skills, and key responsibilities.
2. **Review the user's base resume.** Identify where their experience matches the posting.
3. **Mirror keywords.** For each required skill in the posting, ensure it appears in the tailored resume (only if true). Use the same terminology. If the posting says "stakeholder management," don't say "cross-functional collaboration" (even if they're similar).
4. **Reorder or emphasize.** If the posting emphasizes skill X and the user has that skill, make sure it's prominent. Move relevant bullet points higher. Add skill keywords to the Skills section if they're not already there.
5. **Don't pad.** If a bullet point doesn't strengthen the match, leave it as is or remove it (but only if the resume is too long). Don't add fluff.
6. **Keyword-coverage check.** At the end, list:
   - **Skills present:** Required skills the user has
   - **Skills missing:** Required skills the user doesn't have (gaps to address in the cover note or interview)

## Example output

```
# Tailored Resume: Senior Product Manager at Acme Corp

---

**[User's Name]**  
[Email] | [Phone] | [LinkedIn] | [Location]

---

## Experience

**Product Manager, Widget Inc** (Jan 2022 – Present)  
- Led cross-functional teams (engineering, design, marketing) to launch 3 major features, increasing user engagement by 25%.
- Used SQL and Python to analyze user behavior and inform product roadmap prioritization.
- Managed stakeholder expectations across 5 departments, delivering quarterly updates to leadership.
- Conducted A/B testing and user research to validate hypotheses before engineering investment.

**Associate Product Manager, Beta Labs** (Jun 2020 – Dec 2021)  
- Owned the onboarding flow redesign, improving conversion by 15%.
- Collaborated with engineering to define technical requirements and acceptance criteria.
- Analyzed funnel metrics using Mixpanel and Tableau to identify drop-off points.

---

## Education

**B.S. in Computer Science, University of California, Berkeley** (2016 – 2020)

---

## Skills

Python, SQL, Tableau, Mixpanel, A/B testing, user research, stakeholder management, Agile/Scrum, roadmap prioritization, cross-functional collaboration, data analysis, product analytics

---

## Keyword-Coverage Check

**Skills present (from posting):**
- Python ✓
- SQL ✓
- Stakeholder management ✓
- A/B testing ✓
- User research ✓
- Cross-functional collaboration ✓
- Data analysis ✓

**Skills missing (gaps):**
- Machine learning (posting lists as "nice to have")
- Experience with fintech or payments (industry-specific)

**Recommendation:** Address the ML gap in the cover note by mentioning willingness to learn or adjacent experience (e.g., "I've worked closely with ML engineers on feature prioritization"). The fintech gap is harder to address, but emphasize transferable skills.
```

## After tailoring

1. Present the tailored resume to the user.
2. Ask if they want to make any edits.
3. Once approved, save it as `profile/resumes/[Company]_[Role].md` or `.docx` (depending on the user's preference).
4. Update the tracker: mark this role as "Resume tailored."

## If the user asks to tailor for multiple postings

Do them one at a time. Don't batch unless the postings are extremely similar (same title, same skills, different companies).
