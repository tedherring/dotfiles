---
name: job-application
Description: Help fill out a job application — user pastes the job posting and/or the application form's questions, and gets drafted answers for each field (fit summary, screening questions, free-text boxes). Use when the user is applying to a job and needs help answering application questions. Companion to the cover-letter skill.
argument-hint: "<job-posting-url-or-text> [application questions]"
allowed-tools:
  - read
  - webfetch
  - write
---

# Job application helper

Drafts answers to job application fields. The goal: user reviews, edits,
and pastes — never auto-submits anything.

## Inputs

- **Job posting**: URL (webfetch it) or pasted text.
- **Application questions**: user pastes the form fields, or pastes a
  screenshot description. If the form is long, ask for it in chunks.

## Reference material

- Resume (canonical): `/Users/tedherring/src/jobsearch/resume/Ted Herring -- Senior Platform Engineer Resume.pdf`
  — extract with pypdf if fresher facts are needed:

  ```bash
  python3 -c "
  from pypdf import PdfReader
  r = PdfReader('/Users/tedherring/src/jobsearch/resume/Ted Herring -- Senior Platform Engineer Resume.pdf')
  for p in r.pages: print(p.extract_text())
  "
  ```

- Prior letters/answers: `/Users/tedherring/src/jobsearch/cover-letters/`
  — reuse phrasing the user already approved for similar questions.

## Core facts (do not contradict)

- Senior Platform Engineer / SRE III at Smarsh (2021–present); platform
  support 2019–2021. Atlanta, GA · EST · remote.
- 25+ EKS Anywhere clusters / 300+ nodes on VMware vSphere; Flux→Argo CD
  GitOps migration, golden paths adopted by 7 teams (50+ engineers).
  Istio, Ambassador, Vault, Keycloak, Harbor, Bottlerocket, Velero,
  Prometheus, Datadog. Terraform, Ansible, Python, Bash.
- MS CS + cybersecurity certificate (PSU 2022). ~6 years in tech.
- NEVER invent: years of specific experience, certifications, salary
  numbers, notice period, work authorization, referrals, or answers to
  yes/no screening questions that only the user can truthfully answer.

## How to answer

1. **Categorize each field** before drafting:
   - *Factual* (name, email, LinkedIn, location) — fill from resume,
     mark as [verify].
   - *Screening* (work auth, visa sponsorship, background check,
     relocation, salary minimum, notice period, "are you authorized",
     years-of-experience buckets, on-call willingness) — DO NOT answer.
     List them back to the user as a checklist to answer themselves.
     For yes/no questions where the honest answer is genuinely
     ambiguous (e.g. "do you have X years of Go?"), flag as [judgment
     call] and explain both readings.
   - *Free text* ("why are you interested", "tell us about yourself",
     "describe a project") — draft following cover-letter tone rules:
     mirror the posting's language, concrete accomplishments, honest
     senior-level framing, no "the role isn't about X" constructions.
2. **Draft concisely** — application text boxes are often char-limited;
   keep free-text answers ~100–200 words unless the prompt demands more.
3. **Present as a table or list**: field → answer → [verify]/[judgment
   call]/[user must answer]. User copies what they approve.
4. **Fit sanity check first**: if the posting is a clear mismatch
   (e.g. endpoint-fleet IT roles, backend product roles requiring
   languages/AI production experience Ted lacks), say so BEFORE
   drafting — a perfect answer to a bad-fit job is wasted effort.

## Tone rules (same as cover-letter)

- Describe what the role IS; never "you're not hiring someone to X".
- No defensive phrasing; honest senior platform engineer framing —
  don't inflate to staff/principal.
- Mirror the posting's vocabulary where honest.

## Output

- Text answers in chat (markdown). Optionally save long free-text
  answers as `.md` files in `/Users/tedherring/src/jobsearch/cover-letters/`
  named `YYYY-MM-DD-<company>-application-answers.md` for reuse.
- Never submit forms, never create accounts, never enter real answers
  to screening questions on the user's behalf.
