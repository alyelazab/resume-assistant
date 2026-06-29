---
name: onboard
description: First-run setup for the resume assistant. Use when the user wants to get started, says "set me up", "onboard me", "I uploaded my CV", "learn about me", or when profile.md / experience-bank.md does not exist yet. Reads the user's CV, learns their career, and writes profile.md plus a structured experience-bank.md.
---

# Onboard

Turn the user's CV into two files: `profile.md` (identity) and `experience-bank.md` (a structured, competency-tagged record of everything they've done). Run this once, before any resume tailoring.

## Steps

### 1. Get the CV
Ask the user to provide their CV. Accept any of:
- a path to a PDF, DOCX, or text file (use the Read tool — it reads PDFs directly), or
- pasted resume/LinkedIn text.

If they don't have one handy, offer to build the bank from a short interview instead (fall back to the option-driven questions in step 3 for every section).

### 2. Extract everything
Parse the CV into: name, location, phone, email, links (LinkedIn/GitHub/portfolio/other), each role (company, title, dates, bullets), education, skills, and any projects. Pull dates and titles exactly as written. Don't invent anything that isn't there.

### 3. Fill the gaps with option-driven questions
Ask 2-4 questions, each as a multi-option prompt (never a blank ask), with "Other" always available. Propose likely answers based on what the CV shows. Good targets:
- **Missing metrics**: where a bullet has no number, offer plausible ranges ("Roughly how much did that grow? <10% / 10-30% / 30-100% / 100%+ / not measured").
- **Location string** for the resume header (offer their CV location + a couple of variants).
- **Which link to feature first** (offer the links found, recommend portfolio if present else LinkedIn).
- **Years-of-experience framing** (offer a count derived from their timeline).
- **Role grouping** (offer "list each role separately" vs "group same-company roles").
After each pick, ask them to expand only if it sharpens a bullet.

### 4. Write `profile.md`
Copy `profile.template.md` to `profile.md` and fill every field from the extraction + answers.

### 5. Write `experience-bank.md`
Copy `experience-bank.template.md` to `experience-bank.md` and populate it. For every achievement, add a **competency tag** capturing the underlying skill, not the surface keyword (e.g. an achievement about ranking a backlog gets `[competency: prioritization, surfacing what matters]`). These tags are what make adjacency matching work later. See `examples/sample-experience-bank.md` for the target shape. Set the changelog's first line to today's date.

### 6. Confirm
Summarize what you learned: the roles captured, headline metrics, and a couple of competencies that came through strongly. Tell the user they're set up and can now paste a job link and say **"tailor a resume."**

## Rules
- Never fabricate metrics, titles, or dates. If a number isn't in the CV and the user doesn't give one, leave the bullet qualitative.
- `profile.md` and `experience-bank.md` are git-ignored, so the user's data stays local. Mention this once so they feel safe.
