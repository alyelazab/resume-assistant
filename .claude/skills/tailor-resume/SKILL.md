---
name: tailor-resume
description: Tailor a one-page resume to a specific job. Use when the user says "tailor a resume", "tailor my resume", "make a resume for this role", or shares a job posting link or description. Fetches the job description, rates the match, interviews the user to surface relevant and adjacent experience, appends what it learns to the experience bank, and generates a one-page PDF.
---

# Tailor Resume

Take a job, figure out how well the user fits, mine for the experience that makes them fit better, grow the bank, and produce a tailored one-page resume.

## Prerequisite
If `profile.md` or `experience-bank.md` doesn't exist, the user hasn't onboarded. Run the **onboard** skill first.

## Steps

### 1. Load the user
Read `profile.md` and `experience-bank.md` in full. This is your source of truth for who they are and what they've done.

### 2. Get the job description
- If the user gave a URL, fetch it with WebFetch.
- If the fetch fails or returns junk (login walls, JS-only pages are common on job boards), ask the user to paste the description.
- If the description is thin or vague, state the assumptions you're making about the role.

### 3. Analyze the role
Pull out must-haves vs nice-to-haves, the company's stage and industry, the tools/methods/domains named, and what they likely value in this hire.

### 4. Fit assessment
Rate **Strong Match / Good Match / Stretch / Weak Match**. Explain:
- what aligns, citing specific experience-bank entries,
- what gaps exist and how significant they are,
- any red flags.
Be honest. Don't inflate a stretch into a strong match.

### 5. Gap-analysis interview (option-driven + adjacency)
Check the bank first; never ask about what's already documented. Then ask 2-4 questions, each a multi-option prompt with "Other" available:
- **Direct gaps**: for a required thing the bank doesn't clearly cover, offer likely versions of it the user may have done.
- **Adjacency** (always include at least one): for a requirement with no direct match, identify the core competency behind it, find the nearest competency tag in the bank, and offer 2-4 bridge hypotheses as options. Example: for a B2C "help users find what converts" role, offer a PM who ranked a B2B issues list: *"You've likely done one of these — ranked items by importance for internal users / surfaced the right info to end-users / built logic deciding what mattered. Which is closest?"*
After each pick, ask the user to expand only if it sharpens a bullet.

### 6. Update the experience bank
Append everything new from the interview to `experience-bank.md` with competency tags, and add a dated changelog entry noting the role it came from. Append even items that won't make this resume — the bank should grow. Confirm what you added.

### 7. Select content
Choose the best-fit experiences for THIS role. Existing bank items may beat freshly interviewed ones; pick on relevance, not recency of capture. Decide bullet counts to fill exactly one page (start full: ~5/4/3/2 bullets from most-recent role down, plus Projects, Education, Skills).

### 8. Build the HTML
Copy `templates/resume-template.html` to `output/resume-<company>.html`. Replace:
- `{{NAME}}` from profile.
- `{{CONTACT_LINE}}` as `Location &middot; Phone &middot; Email &middot; <a href="...">Link</a> ...` using the user's preferred link order. Add UTM tags to a portfolio link if they have one (`?utm_source=resume&utm_medium=pdf`).
- the marked Summary / Experience / Projects / Education / Skills regions with tailored content.
Follow every formatting and voice rule in CLAUDE.md: one page, Times New Roman, no banned words, no em dashes except the company/role divider, metrics-first bullets of 1.5-2 lines. Drop the Projects section if the user has none.

### 9. Generate the PDF
Run headless Chrome (NOT Puppeteer):
```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-sandbox --no-pdf-header-footer --print-to-pdf="output/Resume_<FirstLast>_<Company>.pdf" "file://<absolute-path-to>/output/resume-<company>.html"
```
Use the absolute path in the `file://` URL. `<FirstLast>` comes from the name in profile.md; `<Company>` capitalized.

### 10. One-page check and report
Confirm the output is exactly one page (if Chrome split it, trim a bullet or two and regenerate; if there's whitespace at the bottom, add a bullet back). Then report: the match rating, what you added to the bank, and the path to the PDF.

## Rules
- Every claim on the resume traces to the bank, the CV, the JD, or the user's own interview answers. Never fabricate.
- Adjacency means honestly reframing real experience, never manufacturing experience the user doesn't have.
