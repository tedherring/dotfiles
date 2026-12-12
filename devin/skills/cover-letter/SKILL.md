---
name: cover-letter
Description: Draft a tailored cover letter for a job posting and render it as a PDF matching Ted's resume style (Source Sans, one page). Use when the user provides a resume PDF and a job description/posting and asks for a cover letter.
argument-hint: "<resume-pdf> <job-posting-file-or-url>"
allowed-tools:
  - read
  - write
  - edit
  - exec
---

# Cover letter workflow

Produces a one-page PDF cover letter in `~/Downloads/`, styled to match
Ted's resume. Work iteratively: draft → show text → regenerate on feedback.

## Document store (canonical locations)

All career docs live under `~/Downloads/jobsearch/`:

- Resume: `~/Downloads/jobsearch/Ted Herring -- Senior Platform Engineer Resume.pdf`
  — this is the DEFAULT resume; only ask which resume if the user
  explicitly says a different one applies.
- Cover letters: `~/Downloads/jobsearch/cover-letters/`
- Fonts: `~/Downloads/jobsearch/fonts/` (Source Sans 3, already downloaded)

Naming: `YYYY-MM-DD-<company>-<short-slug>.pdf` + matching `.html` source
saved alongside so wording edits can regenerate the PDF. Move (don't copy)
any stray artifacts from `~/Downloads` root into `cover-letters/`.

## Inputs to confirm first

- **Resume**: default is the Senior Platform Engineer PDF above. Ted has
  MULTIPLE resume PDFs in `~/Downloads/` — if the user points at a
  different one, use that; otherwise don't ask. Extract with:

  ```bash
  python3 -c "
  from pypdf import PdfReader
  r = PdfReader('<resume.pdf>')
  for p in r.pages: print(p.extract_text())
  "
  ```

  (`textutil` does NOT extract PDF text — don't use it.)
- **Job description**: user pastes it, or it's a file/URL. If a URL, webfetch
  it first.

## Resume facts to pull (do not guess)

- Contact block: location/timezone, email, phone, LinkedIn, GitHub. Use ONLY
  what's on the resume — no dead links, no old timezone. Current preferred
  resume header pattern: `City, ST • TZ • email • phone • linkedin • github`.
- Real titles/metrics only. Ted is a **Senior Platform Engineer** (SRE III at
  Smarsh): 25+ EKS Anywhere clusters / 300+ nodes on vSphere, Flux→Argo CD
  GitOps migration with golden paths adopted by 7 teams/50+ engineers, Istio,
  Ambassador, Vault, Keycloak, Harbor, Bottlerocket, Velero, Prometheus/
  Datadog. Do NOT inflate to staff/principal and do NOT drag in the older
  resume's weaker claims unless the posting calls for them.

## Letter structure

1. Header block matching resume style: name (bold, ~20pt), title, contact
   line with ` • ` separators, then date.
2. `Hiring Team` / company name (or specific hiring manager if known).
3. `Re: <exact job title>` bold line.
4. 4–5 paragraphs:
   - P1: role + who Ted is + why he's applying (one concrete credential,
     one sentence on what he wants next).
   - P2: demonstrates understanding of what the role IS (mirror the posting's
     own framing — NEVER "the role isn't about X" phrasing; that reads
     arrogant). Attach one real accomplishment as evidence.
   - P3: technical fit — map his stack to their requirements; emphasize
     supply-chain/release-discipline angle when the posting mentions it.
   - P4: leadership/multiplier evidence (mentoring, specs/runbooks, incident
     escalation, cross-team adoption).
   - P5: short close + thanks.
5. `Sincerely,` + bold name.

## Tone rules (user feedback — follow strictly)

- No "you're not hiring someone to X" constructions. Show you understand the
  role by describing what it IS.
- No defensive phrasing ("not because they were mandated" → rephrase).
- Don't overclaim leadership scope; honest "senior platform engineer"
  framing beats inflated "principal" claims.
- Mirror the posting's vocabulary where honest (e.g. "golden paths",
  "supply chain", "GitOps").

## PDF generation (headless Chrome)

1. Work dir: `~/Downloads/jobsearch/cover-letters/` — write `letter.html`
   there (or a temp name), fonts already at `~/Downloads/jobsearch/fonts/`
   so `@font-face` src is `../fonts/SourceSans3.ttf`. Only re-download if
   missing:

   ```bash
   mkdir -p ~/Downloads/jobsearch/fonts && cd ~/Downloads/jobsearch/fonts
   curl -sL -o "SourceSans3.ttf" "https://raw.githubusercontent.com/google/fonts/main/ofl/sourcesans3/SourceSans3%5Bwght%5D.ttf"
   curl -sL -o "SourceSans3-Italic.ttf" "https://raw.githubusercontent.com/google/fonts/main/ofl/sourcesans3/SourceSans3-Italic%5Bwght%5D.ttf"
   ```

2. HTML template essentials: `@font-face` for both weights
   (`font-weight: 200 900`), `@page { size: Letter; margin: 0.9in 1in; }`,
   body `font-weight: 300; font-size: 10.5pt; line-height: 1.38`. See
   `~/Downloads/jobsearch/cover-letters/2026-12-12-elastic-principal-cicd-platform.html`
   for a working example — copy it as the starting template for new letters.

3. Print to PDF:

   ```bash
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
     --headless --disable-gpu --no-pdf-header-footer \
     --print-to-pdf="$HOME/Downloads/jobsearch/cover-letters/YYYY-MM-DD-<company>-<slug>.pdf" \
     "file://$HOME/Downloads/jobsearch/cover-letters/letter.html"
   ```

   (CVDisplayLink errors in output are harmless.)

4. Verify page count + text:

   ```bash
   python3 -c "
   from pypdf import PdfReader
   r = PdfReader('$HOME/Downloads/Ted Herring -- <Company> Cover Letter.pdf')
   print(len(r.pages),'page(s)')
   "
   ```

   Must be exactly 1 page — if 2, tighten margins/font/paragraph spacing
   before cutting content.

## Workflow with the user

- Show the letter TEXT in chat first; iterate on wording before regenerating
  the PDF.
- Regenerate the PDF after every approved wording change — cheap to redo.
- Keep the `.html` source next to each `.pdf` in `cover-letters/` so future
  edits start from the last approved version, not a blank template.
- Screening questions (e.g. DoD IL eligibility, work authorization) are NOT
  letter content — answer those separately and honestly.
