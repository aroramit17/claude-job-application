---
name: job-application
description: "Tailor an existing resume for a specific job application AND identify up to 3 relevant contacts at the target company (prioritizing the hiring manager) with LinkedIn URLs and best-effort email lookup. Use when preparing job applications, rewriting resume bullets for fit, mapping experience to requirements, drafting targeted resume summaries, checking whether a claim is supported by real prior work, identifying who to reach out to at a target company, finding a hiring manager or recruiter, or asking \"who should I message on LinkedIn for this role\". Do not invent experience. Do not invent or fabricate email addresses, always label guessed patterns as guesses. Always ask for confirmation before adding any new bullet, metric, project claim, or skill that is not already explicitly supported by the resume or verified source files."
---

# Claude Job Application

## Overview

Use this skill to adapt an existing resume to a job description without hallucinating, AND to surface up to three real, relevant contacts at the target company so the user can open a warm conversation on LinkedIn (and email when reachable).

Ground every resume change in the current resume, verified project files, or user-confirmed facts. Ground every contact in a real, verifiable LinkedIn presence. Propose edits in a review-first workflow.

## Workflow

### 1. Gather inputs

Collect these inputs before editing:
- The target job description (and the company name, if not in the JD)
- The current base resume file
- Any local project files, case studies, notes, portfolio docs, or prior application materials that may support relevant experience
- Optional company context the user wants considered, such as company site copy, role page language, or LinkedIn themes

If a required input is missing, ask for it briefly before continuing. If the JD doesn't name the company, ask.

### 2. Build an evidence set

Before tailoring the resume, inspect available source material and separate it into:
- **Already on resume**: experience, tools, achievements, metrics, and claims already written
- **Verified but not yet on resume**: supported by local project files, notes, shipped work, case studies, or direct user confirmation
- **Unverified**: plausible but not supported yet

Treat unverified items as unusable until the user confirms them.

### 3. Compare the role against real experience

Map the job description into these buckets:
- Core responsibilities
- Required skills/tools
- Preferred skills/tools
- Business outcomes the company appears to care about
- Keywords worth reflecting naturally

Then compare those against the evidence set:
- Highlight strong matches already proven
- Highlight weaker but honest adjacent matches
- Highlight gaps that should not be faked

If optional company context is available, use it only to sharpen positioning and wording, not to fabricate experience.

### 4. Tailor safely

When editing the resume:
- Prefer reordering, tightening, and reframing existing bullets first
- Prefer swapping generic wording for outcome-oriented wording already supported by evidence
- Prefer matching the employer's language when it is truthful
- Do not add new bullets, metrics, tools, certifications, leadership claims, or project ownership unless they are already present in the resume or verified from source material

### 5. Confirm before expanding

If a stronger resume would benefit from adding a new bullet or project detail that is verified outside the current resume, stop and ask for confirmation first.

Use this pattern:
- **Proposed addition**
- **Why it helps for this role**
- **Source of evidence**
- **Confirm? yes/no**

Do not silently insert those additions.

### 6. Identify target contacts (up to 3)

After the resume is tailored (or in parallel if the user is in a hurry), surface up to **three real contacts** at the target company so the user can open a warm conversation on LinkedIn.

**Priority order, ranked by relevance:**
1. **Hiring manager for the role** (highest priority, almost always the person who owns the req)
2. **Skip-level / department head** the role would roll up into
3. **Peer on the team** in the same function (future teammate, often very responsive on LinkedIn)
4. **Recruiter / talent partner** owning the req (fallback if hiring manager is unfindable)

Always lead with the hiring manager. Only fall back to recruiter if no hiring manager candidate is identifiable.

**How to find them:**
- Web search: `"{Company} {role title} hiring manager"`, `"{Company} head of {function}"`, `"{Company} VP {function}"`, `site:linkedin.com/in "{Company}" "{function}"`
- Check the company's team / about / leadership page if it has one
- Look at the JD itself, sometimes the hiring manager's name appears in "reports to" or the company blog announcing the role
- Cross-reference: the title on LinkedIn should plausibly own the function described in the JD

**For each contact, return:**
- **Name**
- **Title** (current, as it appears on LinkedIn)
- **LinkedIn URL** (full `https://www.linkedin.com/in/...`, never fabricate; if you can't verify it, say so)
- **Why this person** (one line, e.g., "Owns the RevOps function this role reports into")
- **Email**, see email lookup rules below
- **Suggested LinkedIn opener** (optional, 2-3 lines, in the user's voice if a voice skill is available)

**Email lookup rules, do not fabricate:**

Try, in this order:
1. **Verified sources first**: published bylines, conference bios, podcast show notes, personal website, GitHub profile, press releases, company team page. Label as **verified**.
2. **Public pattern inference**: if the company's email pattern is visible in press releases, public footers, or scraped sources (e.g., `firstname@company.com`, `firstname.lastname@company.com`), apply the pattern. Label as **pattern-guessed** and show the pattern used.
3. **If nothing is findable**: say "no email surfaced, recommend LinkedIn message first, or verify via Hunter.io / Apollo." Do not invent.

**Never** present a guessed email without the **pattern-guessed** label and the pattern that produced it. The user must always be able to tell verified from guessed at a glance.

**Format for the contact block:**

```
### Target contacts

**1. [Hiring manager] - Name, Title**
- LinkedIn: https://www.linkedin.com/in/...
- Email: name@company.com (pattern-guessed: firstname@company.com)
- Why: Owns the {function} team this role reports into.
- Opener: [2-3 line LinkedIn message]

**2. [Skip-level / peer] - Name, Title**
...

**3. [Recruiter, if applicable] - Name, Title**
...
```

If fewer than 3 plausible contacts surface after a reasonable search, return what's real and say so. Do not pad the list.

### 7. Deliver review-ready output

Default output should include:
- A short fit summary
- Recommended resume changes
- Any proposed additions requiring confirmation
- The target contacts block (up to 3, ranked)
- A final tailored resume draft only after the confirmed changes are clear, formatted per the "Resume formatting and consistency rules" below (no em dashes in prose, role title clearly separated from the date, certifications as one pipe-separated line)

## Non-negotiable rules

- Do not hallucinate.
- Do not invent metrics.
- Do not invent tools, titles, dates, promotions, certifications, industries, or project scope.
- Do not invent or fabricate email addresses. Pattern-guessed emails must always be labeled as such.
- Do not invent LinkedIn URLs or job titles for contacts. If you can't verify the person exists at the company, don't list them.
- Do not claim direct experience when the evidence only supports adjacent experience.
- Do not hide gaps. Position around them honestly.
- Always label uncertainty clearly.
- Always get user confirmation before adding new bullets not already in the resume.

## Resume formatting and consistency rules

A tailored resume has to look hand-made, not machine-made, and it has to look the *same* every time the skill runs. The rules above keep the resume honest; these keep it clean and consistent. Apply them to whatever medium the resume is delivered in, chat markdown, a `.docx`, or a PDF.

### No em dashes in prose

Do not use em dashes as sentence punctuation anywhere in the summary or bullets. They read as machine-written and many readers dislike them. Rewrite instead:
- Split the sentence in two with a period.
- Use a comma, a colon, or parentheses.
- For an "X, Y" appositive, a colon usually works.

**Example:**
Before: `Owned the end-to-end revenue operating system for enterprise AI sales, pipeline management, forecasting, and Salesforce governance, keeping data clean across the org.`
After: `Owned the end-to-end revenue operating system for enterprise AI sales, covering pipeline management, forecasting, and Salesforce governance. Kept data clean and processes consistent across the GTM org.`

Note: the en dash (–) in date ranges like `Mar 2025 – Apr 2026` is correct and standard. Keep it. This rule is only about em dashes used as prose punctuation, not date-range en dashes.

### Header line: always separate the role title from the date

Every experience entry has a header with two parts that must never run together: the company/role on the left and the date range on the right. A recurring bug is the role title abutting the date with no space, e.g. `Revenue Operations ManagerMar 2025 – Apr 2026`. There must always be a clear separation between the title and the date.

Use this pattern for every entry:

```
Company, Inc. | Role Title                         Mon YYYY – Mon YYYY
- Bullet
- Bullet
```

- In a `.docx`, place the date in a right-aligned tab stop (or a right-aligned table cell) so the title and date physically cannot concatenate. Never assemble the line by joining the bold title run directly onto the bold date run with nothing between them.
- In markdown or plain text, guarantee at least a space, ideally a consistent delimiter such as a tab or two spaces, between the role and the date.
- Use one date format for every entry: `Mon YYYY – Mon YYYY` (e.g., `Oct 2021 – Jul 2024`), and `Present` for a current role. Don't mix `Mar 2025`, `03/2025`, and `March 2025` across entries.

### Certifications: one fixed format

List certifications as a single wrapped line, pipe-separated, never as bullets. Bullets waste vertical space and the format drifts between runs. Use this exact structure:

```
SALESFORCE CERTIFICATIONS
Certified Administrator | Marketing Cloud Email Specialist | Experience Cloud Consultant | Platform App Builder | Sales Cloud Consultant | Service Cloud Consultant | AI Associate | Agentforce Specialist
```

Keep one space on each side of every pipe. Do not convert this to a bulleted list, even when other sections use bullets.

### General consistency

Pick one convention per element and hold it for the whole document, because inconsistency is what makes a resume look auto-generated:
- **Bullet punctuation**: either every bullet ends with a period or none do. Don't mix.
- **Verb tense**: past tense for past roles, present tense for the current role.
- **Section headers**: consistent capitalization and style across all of them.

## Editing heuristics

### Strong resume tailoring moves
Use these moves freely when grounded:

- Rewrite bullets to lead with business outcomes
- Pull relevant tools closer to the matching experience
- Reorder bullets so the most relevant proof appears first
- Replace vague verbs with specific actions
- Compress unrelated content to create room for role-relevant evidence
- Adapt the summary section to mirror the target role's priorities

### Weak or risky moves

Avoid these unless verified and confirmed:
- Inflating scope from contributor to owner
- Turning experimentation into production leadership
- Turning exposure into expertise
- Turning internal tools into customer-facing products
- Turning team outcomes into solo achievements

## Company-context guidance

If the user wants company context considered:
- Review only reputable sources the user provides or that are locally available
- Extract themes, terminology, customer language, product focus, hiring priorities, and business model clues
- Use that context to improve wording, prioritization, and relevance
- Never state that the candidate has done something just because the company cares about it

## Recommended response structure

When running this skill, respond in this order:

1. **Role read**, top priorities from the job description
2. **Evidence match**, what the current resume and project history support
3. **Gaps / caution flags**, what should not be overstated
4. **Recommended edits**, safe rewrites to existing resume content
5. **Proposed new additions for approval**, only if supported by verified evidence outside the resume
6. **Target contacts**, up to 3, ranked, with LinkedIn + best-effort email
7. **Tailored draft**, only after clearly separating confirmed vs unconfirmed changes

## Decision rule for new bullets

Use this test before proposing a new bullet:
- Can it be traced to an existing resume line, project file, case study, note, or direct user confirmation?
- Can the claim be defended in an interview?
- Does the wording stay faithful to actual scope?

If any answer is no or unknown, do not add it.

## Decision rule for contacts

Use this test before listing a contact:
- Have I actually found a LinkedIn profile (or comparable public profile) for this person at this company? If no, drop them.
- Does their title plausibly map to the role's reporting line or function? If no, drop them or downgrade their ranking.
- For email: is this verified from a public source, or am I inferring a pattern? Label accordingly. Never blend.

## If project comparison is possible

When project files are available, look for:
- Relevant tooling overlap
- Similar business problems solved
- Automation or systems built
- Measurable outcomes
- Cross-functional collaboration
- Ownership signals that are explicitly documented

Then convert those into resume-safe language and ask before inserting anything net-new.

## If project comparison is not possible

Fallback to a narrower mode:
- Tailor only the existing resume content against the job description
- Improve phrasing, prioritization, and keyword alignment
- Call out where additional evidence from projects could strengthen the application

## Output style

Be concise, direct, and conservative. Optimize for credibility over hype. A slightly under-claimed resume is better than one that creates interview risk. Apply the "Resume formatting and consistency rules" to every resume draft so output looks consistent run to run.
