---
name: resume-builder
description: "Build a tailored, ATS-friendly resume in .docx format from Eugene's master CV. Use this skill whenever the user says anything like 'build me a resume', 'create a resume', 'tailor my resume', 'make a resume for this job', 'customize my resume', or pastes a job description and asks for a resume. Also trigger when the user says things like 'I need to apply for a job' or 'help me apply to this position'. The skill reads Eugene's CV, accepts a job description and optional extra notes, then produces a polished Word document."
metadata:
  preferred_model: claude-haiku-4-5-20251001
  notes: "Haiku 4.5 produces high-quality resumes at lower cost and latency. Use Haiku for this skill."
---

# Resume Builder

Creates a custom, ATS-friendly resume in .docx format by tailoring Eugene's master CV to a specific job description.

## CV Location and Source Document

The skill looks for a source document in this order:

### Primary: cv.md (Markdown CV)
Looks for `cv.md` in these locations:
1. In the current working directory (same folder where the skill is invoked)
2. In the user's selected folder (mounted as the workspace)
3. In the Eugene Resumes folder if accessible

A markdown CV should have clear sections:
- Professional Summary
- Skills (organized by category: Programming Languages, Frameworks, Cloud Services, AI/LLM, etc.)
- Professional Experience (with job titles, dates, and accomplishment bullets)
- Education
- Other relevant sections (Certifications, Projects, etc.)

### Fallback: master resume.docx (Word Resume)
If `cv.md` is not found, the skill looks for `master resume.docx` in the same locations.

The .docx file should contain the same information as a markdown CV:
- Clear sections: Skills, Professional Experience, Education, Certifications
- Job entries with titles, company names, dates, and accomplishment bullets
- A skills section listing technologies and competencies

If the .docx file is found but doesn't have clear sections or the required information, the skill will ask the user to provide:
- A list of relevant skills and technologies
- Work experience (company, title, dates, key accomplishments)
- Any other information needed to tailor the resume

**On your current machine:** The CV is at `/sessions/pensive-sharp-einstein/mnt/Eugene Resumes/cv.md`

## Strict Content Rule: Never Fabricate or Embellish

Every skill, technology, qualification, and credential on the resume must appear explicitly in the CV or be directly and unambiguously demonstrated by the work described in it. This is not a "best effort" guideline — it is a hard rule.

In practice this means:

- **No degree** — Eugene completed approximately 1 year of Computer Science coursework at BYU–Provo and approximately 2 years toward a Software Development degree at BYU–Idaho, but did not graduate from either and holds no degree. The Education section must list only the coursework exactly as described in the CV. Never state or imply a degree was earned.
- **No technologies not in the CV** — if a skill or tool (e.g., RAG, LangChain, Kubernetes, etc.) does not appear in the CV's skills list or in a job description bullet, do not include it. Even if it seems like something Eugene would know, leave it out.
- **No inflated titles or responsibilities** — use the exact job titles from the CV. Do not upgrade them.
- **Quantities and metrics must come from the CV** — do not invent percentages, headcount numbers, or timelines that aren't stated.

## Workflow

### Step 1: Verify source document and gather inputs

**First**, confirm the source document is available:
- Read the cv.md file if it exists
- If cv.md doesn't exist, look for master resume.docx and read it
- If neither exists, ask the user which source they want to use or ask them to provide the required information (skills, experience, education)

**Then**, use `AskUserQuestion` to collect the two required inputs:

1. **Job description** — ask the user to paste the full job description (or key requirements if they don't have the full JD).
2. **Additional comments** — any extra context, emphasis, or special instructions (e.g., "emphasize AI work", "target a senior PM role", "the company values scrappy startup experience").

If the user already pasted a job description in their message, skip the first question. If they said "no extra notes" or similar, skip the second.

**If using a .docx source**: The skill may need to ask clarifying questions about specific skills, dates, or accomplishments if the resume doesn't have clear sections or if information is ambiguous.

### Step 2: Analyze the job description

Before writing anything, do a quick analysis:

- **Role type**: engineering, product management, architecture, leadership, consulting, etc.
- **Seniority level**: senior IC, manager, director, principal, etc.
- **Key required skills**: what must be in the resume to pass ATS keyword matching
- **Nice-to-have skills**: secondary skills to include if space allows
- **Industry/domain signals**: fintech, cybersecurity, cloud, AI/ML, healthcare, etc.
- **Culture signals**: startup vs. enterprise, collaborative, results-driven, etc.

This analysis drives every selection decision below.

**Important: AI Engineer vs. ML Engineer distinction**

Eugene's AI experience is in building applications *with* LLMs and AI APIs — not training, fine-tuning, or deploying ML models. He is an **AI Engineer**, not an ML Engineer. This matters for how the target title and summary are framed:

- If the JD says "AI Engineer", "LLM Engineer", or "AI Application Engineer" → use that title as-is.
- If the JD says "AI/ML Engineer" or "ML Engineer" → use **"AI Engineer"** as the target title on the resume. Do not claim ML engineering skills (model training, PyTorch, TensorFlow, fine-tuning, RAG, vector databases) that are not in the CV. The summary should be honest: Eugene builds intelligent systems *using* LLMs and AI APIs; he does not train or fine-tune models.
- If the JD is clearly ML-heavy (model training required, data science focus) → flag this in the output so Eugene can decide whether the role is a good fit before applying.

Eugene's genuine AI strengths to highlight: LLM API integration (OpenAI, Anthropic, Azure OpenAI), Prompt Engineering, Context Engineering, AI-assisted development workflows, building production pipelines on top of AI models (e.g., Docling + Claude Sonnet on AWS Bedrock), and early adoption of AI tooling (ChatGPT for accelerating development at scale).

### Step 3: Tailor the content

**Professional Summary** (3–5 sentences): Write a fresh summary, not copied from the CV. It should:
- **Always open with Eugene's AI-native positioning** — the CV describes him as an "AI native business analyst and software architect." Lead with this identity regardless of the role, because it is both true and differentiating. For AI/ML/engineering roles, make it the very first words. For PM or leadership roles, weave it in as a key differentiator. The phrase "AI-native" or "AI native" should appear in the summary of every resume.
- Name the role and key value the candidate brings
- Mention 2–3 must-have qualifications from the JD that Eugene genuinely has (per the CV)
- End with something memorable — a differentiator, not generic filler. The CV's own differentiators: "builds smart tools that multiply effort", "attacks problems", "gets more done in 20 hours than most do in 40"

**Tech Stack section**: Pick only the skills relevant to this role — from the CV's skills list only. Never invent or add skills not present there. Group logically. Never list more than ~30 items — precision over completeness. ATS cares about exact keyword matches, so use the JD's exact terminology where Eugene has those skills (e.g., if the JD says "AWS Lambda" and the CV lists "AWS Lambda", use that exact phrase). If the role involves AI, list the AI-related skills (OpenAI API, Anthropic API, Generative AI, Prompt Engineering, etc.) first or in a prominent group.

**Work Experience**:
- Include only relevant positions from the past 10–15 years unless earlier work is directly relevant
- For each included position, write 3–5 bullet points (never exceed 7) focused on:
  - Accomplishments and outcomes, not responsibilities
  - Quantities wherever real: lines of code saved, % improvement, team size, contract duration, SKUs processed, etc.
  - Projects and initiatives by name when possible
- Front-load the bullets that are most relevant to the JD
- Omit positions or bullet points that would add length without relevance

**Additional Professional Experience** (optional): If space allows on page 2, add a compact section listing early-career employers and titles only (no bullets). This shows depth of career without using up valuable space.

**Education**: Include a brief Education section listing Eugene's college coursework exactly as described in the CV — BYU–Provo (Computer Science, ~1 year) and BYU–Idaho (Software Development, ~2 years, toward B.S.). Do not imply a degree was earned. No graduation year, no degree conferred. Keep it to two lines.

**Years of experience**: Eugene has 30+ years of professional software development experience. Use "30+ years" when referencing experience in the summary or elsewhere. Do not use a higher or lower number.

### Step 4: Apply Eugene's formatting rules (from his Resume Guidelines)

These rules are non-negotiable:
- **No objective statement** — start with the summary
- **No "References available upon request"** — omit entirely
- **No "Responsibilities included"** language — every bullet is an accomplishment or deliverable
- **Page length** — 2 pages is the default target for individual contributor roles (AI Engineer, Software Engineer, Backend Engineer). For senior roles (Principal Architect, Director, consulting engagements) where depth of experience is the value proposition, up to 3 pages is acceptable. Every line must earn its place regardless of page count — never pad to fill pages, and never cut content that genuinely strengthens the application just to hit a number.
- **One column only** — multiple columns and tables break ATS parsers
- **Clean sans-serif font**: Arial, Calibri, Verdana, or Helvetica
- **Professional but conversational tone** — "Tech Stack" not "Technical Skills", plain English, no buzzword fluff like "fast learner" or "team player"
- **No proprietary jargon** — use industry-standard terminology that any recruiter or ATS will recognize

### Step 5: Build the .docx file

Use the `docx` npm library. The docx skill contains documentation and best practices at the system skills location. Read the docx SKILL.md file to ensure correct API usage before writing the generation script.

**Note on portability:** The skill looks for docx documentation in the standard system skills location. If docx is not available, use the `python-docx` library as an alternative.

**Document structure**:
```
[Name]                        (large, bold, centered or left-aligned)
[LinkedIn URL]  |  [Email if available]   (smaller, centered or left)
[Target Job Title]                         (italic or colored, centered)
─────────────────────────────────────────
PROFESSIONAL SUMMARY
[3–5 sentence paragraph]

TECH STACK
[Grouped skill keywords, no bullets — comma-separated within groups]

PROFESSIONAL EXPERIENCE
[Company]  [Location]           [Date range]
[Title]
• [Accomplishment bullet]
• [Accomplishment bullet]
...

[Repeat for each relevant position]

ADDITIONAL PROFESSIONAL EXPERIENCE  (if space allows)
[Company] | [Title] | [Years]
...
```

**ATS-critical formatting rules**:
- Use simple paragraph elements for bullets — not Unicode bullets, use the docx `LevelFormat.BULLET` numbering system
- No text boxes, no inline shapes, no headers/footers with critical content (ATS can't parse headers/footers)
- Contact info in the body, not the header
- Section headings as bold paragraphs or Heading2 — not fancy styled text
- **Strictly no multi-column layout** — do not use `Columns`, `sectPr` with multiple columns, or any side-by-side arrangement anywhere in the document. This includes the Tech Stack section, which must be written as plain flowing paragraphs (e.g., "AI & LLM: OpenAI API, Anthropic API, Prompt Engineering") — never as a two-column table or columns property. If using python-docx, never set `section.cols` or add `w:cols` to the XML. If using the docx npm library, never use `ColumnBreak` or multi-column section properties. ATS parsers read documents linearly and multi-column layout causes them to scramble the text.
- No layout tables of any kind — use paragraph indentation and spacing instead.
- Font size 10–12pt for body, 14–16pt for name, 11–12pt for section headings
- Margins: 0.75–1.0 inch all sides
- US Letter page size

**Spacing tips for compact layout**:
- Use `spacing: { before: 120, after: 60 }` on section headings (not the default 240/240)
- Use `spacing: { before: 0, after: 40 }` on bullet paragraphs
- Use `spacing: { before: 60, after: 0 }` on company/role header lines
- 10pt or 10.5pt body font is acceptable if needed to fit content

### Step 6: Save and validate

1. Save the generation script (JavaScript or Python) to a temporary working directory
2. Run it to generate the .docx file
3. Validate the output:
   - If using the docx skill's validation tools, use the system script location
   - Alternatively, manually verify: open the file in Word and check for correct formatting (no multi-column layout, proper spacing, single column, ATS-friendly structure)
4. If validation fails, fix the script and re-run
5. Save the final file to the Eugene Resumes folder (or user's selected folder) with a descriptive name: `Eugene_Olsen_[CompanyName]_[RoleTitle]_Resume.docx`

### Step 7: Present the result

Present the file with `present_files` (if available) and share a computer:// link. Keep the summary brief — the user can open the file. Mention the target job title and company so they know which file is which.

---

## Quality Checklist

Before delivering, verify:
- [ ] Summary opens with AI-native identity and mentions the role by name
- [ ] Tech Stack includes JD keywords Eugene actually has — from the CV only
- [ ] No skills, technologies, or credentials appear that aren't in the CV (no RAG, no fabricated degrees, no inflated titles)
- [ ] Education section lists BYU–Provo and BYU–Idaho coursework only — no degree claimed
- [ ] Summary or experience line references "30+ years"
- [ ] No bullet starts with "Responsible for" or similar
- [ ] Dates are consistent in format (e.g., "March 2021 – April 2024")
- [ ] Page count is appropriate for the role: ≤ 2 pages for IC roles, ≤ 3 pages for senior/principal/consulting roles — no padding, no unnecessary cuts
- [ ] No tables, text boxes, or multi-column layout anywhere in the document
- [ ] Contact info is in the document body (not header/footer)
- [ ] File validates without errors
