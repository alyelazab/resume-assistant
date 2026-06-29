# Resume Assistant

A personal, AI-powered job-search assistant that runs inside [Claude Code](https://claude.com/claude-code). It learns your career from your CV once, then tailors a sharp one-page resume to any job you apply to, getting smarter every time you use it.

## What it does

1. **Onboarding (once):** you give it your CV. It reads it, asks a few quick questions, and builds two local files: your profile and an *experience bank* (a structured record of everything you've done, tagged by underlying skill).
2. **Tailor a resume (every job):** you paste a job link. It fetches the description, tells you how strong a match you are, then interviews you to surface relevant experience, including transferable experience you might not have thought to mention. Whatever it learns gets saved to your experience bank, so it never forgets again. Then it produces a tailored one-page PDF.

The more jobs you run through it, the richer your experience bank gets, and the better each resume becomes.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- **Google Chrome** (used to generate the PDF)

> **macOS:** works out of the box.
> **Linux / Windows:** the PDF step calls Chrome at a macOS path. Change the one Chrome path in `CLAUDE.md` and in `.claude/skills/tailor-resume/SKILL.md` to your Chrome/Chromium binary (e.g. `google-chrome` on Linux, `chrome.exe` on Windows). Everything else is the same.

## Setup

1. Clone this repo and open the folder in Claude Code.
2. Say **"set me up"** (or `/onboard`) and give it your CV — a path to a PDF, or just paste the text.
3. It writes your `profile.md` and `experience-bank.md`. You're ready.

## Daily use

Paste a job posting link and say **"tailor a resume."** That's it. You'll get a match rating, a short interview, and a one-page PDF in the `output/` folder.

If a job link can't be fetched (some boards block it), it'll ask you to paste the description instead.

## Your data stays yours

`profile.md`, `experience-bank.md`, and everything in `output/` are git-ignored. If you fork or push this repo, your personal data does **not** go with it, only the reusable template does. That's by design, so you can share this project freely.

## What's in here

| File | Purpose |
|------|---------|
| `CLAUDE.md` | The assistant's instructions: resume rules, voice, workflow. |
| `.claude/skills/onboard/` | The first-run CV onboarding skill. |
| `.claude/skills/tailor-resume/` | The per-job resume tailoring skill. |
| `templates/resume-template.html` | The locked one-page layout. |
| `profile.template.md` | Blank identity skeleton (your real `profile.md` is generated). |
| `experience-bank.template.md` | Blank bank skeleton (your real bank is generated). |
| `examples/sample-experience-bank.md` | A filled example so you can see the target shape. |
| `output/` | Generated resume HTML and PDFs land here. |

## Customizing the style

The default resume is a tight, one-page, Times New Roman layout with a strict no-fluff voice. If you want a different look, edit the CSS in `templates/resume-template.html` and the formatting rules in `CLAUDE.md`. The spacing in the template is tuned to fit one page, so adjust carefully.
