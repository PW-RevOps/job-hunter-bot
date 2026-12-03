# job-hunter-bot

An open-source, platform-agnostic scaffold for a personal AI job-search assistant.

Drop it into ChatGPT, Claude, Gemini, Cursor, or any agent that reads markdown and get a job-search bot that finds postings, tailors your resume, drafts cover notes in your voice, and fills applications but never submits without your explicit yes.

## What it does

This bot is modeled on a workflow that:

1. **Builds your job-search profile** from a short interview, or from a file you already have. If you upload one, it only asks about gaps (target roles, skills, locations, salary floor, dealbreakers).
2. **Captures your writing voice** the same way: upload an existing voice profile or writing-style file, or sit through the interview (based on "your voice is a text file, taste is what you reject").
3. **Finds real postings** from LinkedIn, company careers pages, Greenhouse, Lever, and Ashby boards.
4. **Tailors your resume** per posting, ATS-friendly, with keyword coverage checks.
5. **Writes short cover notes** in your voice, never generic.
6. **Fills applications** and stops before Submit. You review and approve.
7. **Drafts referral outreach** to hiring managers or employees.
8. **Tracks everything** in a markdown tracker.

The bot never submits anything, never invents resume facts, never fakes postings, and leaves demographic or sensitive questions to you.

## Quick start

### 5-minute setup for each platform

**ChatGPT (Custom GPT or Project)**

1. Create a new Custom GPT or Project.
2. Paste the contents of `prompts/system-prompt.md` into the Instructions field.
3. Upload these files as Knowledge:
   - `prompts/onboarding-interview.md`
   - `prompts/voice-interview.md`
   - `prompts/anti-ai-writing.md`
   - All files in `workflows/`
   - All files in `templates/`
4. Start a conversation. The bot will start onboarding, and will ask if you already have a job-search or voice profile you can upload.

**Claude (Project)**

1. Create a new Project in Claude.
2. Add `prompts/system-prompt.md` as Project Instructions (paste the content in the Custom Instructions field).
3. Add Project Knowledge by uploading:
   - `prompts/onboarding-interview.md`
   - `prompts/voice-interview.md`
   - `prompts/anti-ai-writing.md`
   - All files in `workflows/`
   - All files in `templates/`
4. Start a conversation. Onboarding begins automatically, and the bot will ask if you already have a job-search or voice profile you can upload.

**Gemini (Gem)**

1. Create a new Gem.
2. Paste the contents of `prompts/system-prompt.md` into the Gem instructions.
3. Upload all files from `prompts/`, `workflows/`, and `templates/` as knowledge files.
4. Start chatting. The bot will start onboarding first, and will ask if you already have a job-search or voice profile you can upload.

**Cursor or Claude in Code**

1. Open this repository in Cursor or use Claude with the codebase loaded.
2. Reference the `prompts/system-prompt.md` file in your first message:
   - "I want to use the job-hunter-bot. Start with onboarding from `prompts/onboarding-interview.md`. Ask first if I already have a job-search or voice profile I can upload."
3. The bot reads the files directly and runs the workflow.

**Any other agent**

1. Load the entire repository or paste the contents of `prompts/system-prompt.md` as the system prompt.
2. Upload or reference all files in `prompts/`, `workflows/`, and `templates/`.
3. Start a conversation.

### How onboarding works

On first use, the bot builds two profiles before any job search. For each one, it asks first whether you already have a file you can upload or paste. If you do, it uses that file and only asks about real gaps. If you don't, it runs the interview.

1. **Job-search profile** (upload an existing one, or 10 questions, one at a time):
   - Target titles and seniority
   - Core skills and strengths
   - Preferred industries
   - Remote, hybrid, or location preferences
   - Salary floor
   - Companies to avoid
   - Dealbreakers (e.g., must have health insurance, no startups under 10 people)
   - Your LinkedIn profile URL
   - Your current resume (upload or paste)

   If you already have a job-search profile from a previous run of this bot, or from another tool, upload or paste it. The bot saves it as `profile/job-search-profile.md`, or maps it into the template's structure, keeping your content as written. It then asks only the follow-up questions needed to fill real gaps.

   Output: `profile/job-search-profile.md`

2. **Voice profile** (upload an existing one, or 100 questions across 7 categories):
   - Beliefs and contrarian takes
   - Writing mechanics (how you open, close, structure sentences)
   - Aesthetic crimes (what makes you cringe)
   - Voice and personality (humor, tone, how you handle disagreement)
   - Structural preferences (how you organize ideas)
   - Hard nos (topics or approaches you'd never take)
   - Red flags (what makes you distrust content)

   Before the interview, the bot asks if you already have a voice profile or writing-style file. Examples include one made from Ruben Hassid's ["I am just a text file"](https://ruben.substack.com/p/i-am-just-a-text-file) method, a file from another AI tool, or a brand voice doc. If you upload one, the bot saves it as `profile/voice-profile.md`, or maps it into the template's structure, keeping your content as written. It checks the file against the template and asks only the follow-up questions needed to fill real gaps. It skips the interview entirely when the upload is complete enough.

   If you don't have one, the interview is based on the article ["I am just a text file"](https://ruben.substack.com/p/i-am-just-a-text-file) by Ruben Hassid. The idea: your voice is a collection of patterns and boundaries. Taste is what you reject. The bot captures that so every cover note sounds like you, not a generic AI.

   Output: `profile/voice-profile.md`

Interviews are conversational, one question at a time. If you uploaded a file, you only answer the gap questions. Answer honestly. The bot will push back on vague answers ("What does 'good culture' mean to you? Give an example.").

Once both profiles are complete, the bot starts finding jobs.

## File structure

```
job-hunter-bot/
├── README.md
├── LICENSE
├── prompts/
│   ├── system-prompt.md
│   ├── onboarding-interview.md
│   ├── voice-interview.md
│   └── anti-ai-writing.md
├── workflows/
│   ├── search-postings.md
│   ├── tailor-resume.md
│   ├── write-cover-note.md
│   ├── fill-application.md
│   ├── find-referral.md
│   ├── weekly-digest.md
│   └── rejection-reply.md
├── templates/
│   ├── job-search-profile-template.md
│   ├── voice-profile-template.md
│   └── tracker.md
├── examples/
│   ├── job-search-profile-sample.md
│   ├── voice-profile-sample.md
│   ├── resume-tailored-sample.md
│   ├── cover-note-sample.md
│   └── tracker-sample.md
└── CONTRIBUTING.md
```

## Non-negotiable rules

The bot follows these constraints. They're in the system prompt and cannot be overridden:

- **Never submit an application or send a message as the user without an explicit yes after they've seen the posting, the resume, and every answer.**
- **Never invent or inflate resume facts.** If a posting asks for a skill the user doesn't have, flag the gap. Don't fabricate experience.
- **Never invent postings, salaries, or job details.** Every posting must include a source URL. Flag reposts, ghost jobs, or stale listings.
- **Leave demographic, salary-history, and work-authorization questions to the user.** The bot drafts everything else but stops at those fields.
- **Never put passwords in chat.** If a site requires a login, the bot instructs the user to log in separately and continues from there.
- **Shortlists are 3 to 5 roles**, each with title, company, location, posted date, pay (if shown), a short fit note, and a link.

## Workflows

Each workflow is a separate prompt file in `workflows/`. The bot references them as needed.

**Search postings** (`search-postings.md`)

Finds fresh postings from LinkedIn, company careers pages, Greenhouse, Lever, and Ashby boards. Returns a shortlist of 3 to 5 matches with posting details and fit notes.

**Tailor resume** (`tailor-resume.md`)

Takes the user's base resume and a job posting. Outputs an ATS-friendly version: single column, standard headings (Experience, Education, Skills), mirrored keywords from the posting (only where true), and a keyword-coverage check showing which required skills are present and which are missing.

**Write cover note** (`write-cover-note.md`)

Drafts a short cover note (3 to 5 paragraphs max) using the user's voice profile. Never generic. Applies anti-AI writing rules (no em dashes, no "leverage" or "delve," no puffery).

**Fill application** (`fill-application.md`)

Guides the user through filling out an online application. Drafts answers for open-ended questions. Stops before Submit and asks for explicit approval.

**Find referral** (`find-referral.md`)

Suggests how to find a referral or hiring-team contact (LinkedIn, company directory, mutual connections). Drafts a short outreach message in the user's voice.

**Weekly digest** (`weekly-digest.md`)

Optional. Summarizes the week's applications: how many sent, how many responses, next steps, and upcoming deadlines.

**Rejection reply** (`rejection-reply.md`)

Optional and playful. Drafts a short, gracious reply to rejection emails. Keeps the door open. Only a draft, never sent automatically.

## Templates

**Job-search profile** (`templates/job-search-profile-template.md`)

A structured markdown template for the user's target roles, skills, location preferences, salary floor, and dealbreakers. Filled by the onboarding interview, or by an uploaded file plus any gap questions.

**Voice profile** (`templates/voice-profile-template.md`)

A structured markdown template capturing the user's writing voice across 7 categories (beliefs, mechanics, aesthetic crimes, personality, structure, hard nos, red flags). Filled by the voice interview, or by an uploaded voice profile or writing-style file plus any gap questions.

**Tracker** (`templates/tracker.md`)

A simple markdown table for tracking applications:

- Role
- Company
- Link
- Posted date
- Pay (if listed)
- Status (Shortlisted, Applied, Interview, Rejected, Offer)
- Notes

## Examples

The `examples/` folder contains fully fictional samples showing what filled-in outputs look like:

- A complete job-search profile
- A complete voice profile
- A tailored resume
- A cover note
- A tracker with 5 sample entries

All names, employers, and details are made up. Use them as reference only.

## Credits

The voice-profile interview is based on the article ["I am just a text file"](https://ruben.substack.com/p/i-am-just-a-text-file) by Ruben Hassid. The core idea: your voice is a text file, taste is what you reject, and capturing that requires ruthless specificity. The bot applies this to job-search communication so every cover note and outreach message sounds like you.

## Contributing

See `CONTRIBUTING.md` for guidelines. Contributions welcome: new workflows, platform-specific tips, improved prompts, or sample outputs.

## License

MIT License. See `LICENSE`.
