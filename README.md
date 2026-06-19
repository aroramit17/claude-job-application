# Claude Job Application Skill

A [Claude Skill](https://www.anthropic.com/news/skills) that tailors an existing resume to a specific job description **without hallucinating**, and surfaces up to three real, relevant contacts at the target company (hiring manager first) with LinkedIn URLs and best-effort, clearly-labeled email lookup.

It runs a review-first workflow: every resume change is grounded in your current resume, verified project files, or facts you confirm. Nothing gets invented. Gaps get positioned honestly instead of faked.

## What it does

- Maps the job description into responsibilities, required/preferred skills, and the outcomes the company cares about
- Compares that against an evidence set built from your real materials
- Proposes safe rewrites (reorder, tighten, reframe) before anything net-new
- Asks for confirmation before adding any bullet, metric, tool, or claim not already supported
- Finds up to 3 ranked contacts to reach out to, labeling verified vs pattern-guessed emails
- Outputs a clean, consistently formatted tailored draft (no em dashes in prose, role title separated from dates, certifications on one pipe-separated line)

## Install

### Claude.ai (web / desktop / mobile)

1. Download `SKILL.md` from this repo (or clone the repo).
2. Zip the skill folder so the archive contains `SKILL.md` at its root:
   ```bash
   zip -j job-application.zip SKILL.md
   ```
3. In Claude, go to **Settings → Capabilities → Skills** and upload the zip.
4. Start a chat and paste a job description plus your resume. The skill triggers automatically on job-application work.

### Claude Code

Drop the folder into your skills directory so the structure looks like:

```
~/.claude/skills/job-application/
└── SKILL.md
```

Claude Code picks it up on the next session.

> Note: skill installation locations and UI can change. If these steps don't match what you see, check the current docs at https://docs.claude.com and https://support.claude.com.

## Usage

Give Claude three things and let the skill do the rest:

1. The **job description** (and the company name if it isn't in the JD)
2. Your **current resume**
3. Optional: **project files, case studies, or notes** that support relevant experience

Then ask something like:

> "Tailor my resume for this role and find who I should reach out to."

## Design principles

- **Honesty over hype.** A slightly under-claimed resume beats one that creates interview risk.
- **Confirm before expanding.** New bullets need a traceable source and your yes.
- **Never fabricate contacts or emails.** Pattern-guessed emails are always labeled with the pattern used.
- **Consistent formatting every run** so output never looks auto-generated.

## License

MIT. See [LICENSE](LICENSE).
