# AI Job Application & Interview Prep Toolkit

A plug-and-play, two-skill workflow for **Google Workspace + AI Assistants (Gemini)** that turns any job description (text, link, or screenshot) into:

1. A **tailored, ATS-friendly CV** saved as a Google Doc in Drive (with a **1-click PDF download link**)
2. A **short, ready-to-send Gmail draft** addressed to the recruiter
3. A **newest-first row** in your structured **Job Application Tracker** (with duplicate detection & compact row sizing)
4. A **comprehensive, multi-page 2-Hour Interview Prep Guide** (Basic → Intermediate → Advanced → Behavioral/STAR) grounded strictly in your real resume projects, with a **1-click PDF download link**

**Zero hardcoded personal details.** Everything is discovered dynamically from your own Google Drive workspace.

---

## Starter Kit Google Doc (Quick Read / Copy-Paste)

Prefer reading or copying from Google Docs? Open the interactive Starter Kit guide here:

- **Starter Kit Google Doc:** [AI Job Application & Interview Prep - Starter Kit](https://docs.google.com/document/d/1ZWqkxu-sQE79nMZ7KtOucoS2yFFXn9x3CptVOGkJKo0/edit) *(Note for repo owner: set this Doc's Share setting to "Anyone with the link — Viewer" before sharing publicly.)*

---

## Repository Structure

```text
ai-job-application-toolkit/
├── README.md                                  # Setup & usage guide
├── LICENSE                                    # MIT License
├── skills/
│   ├── job-application-pack/
│   │   └── SKILL.md                           # Skill 1: Tailored CV + Gmail draft + Tracker logging
│   └── deep-interview-prep/
│       └── SKILL.md                           # Skill 2: Multi-page 2-Hour Interview Prep Guide
└── templates/
    └── Job_Application_Tracker_Template.xlsx  # Optional blank tracker template (Applications + My Profile)
```

---

## How the Two Skills Work Together

| Skill | Purpose | Key Outputs |
| :--- | :--- | :--- |
| **`job-application-pack`** | Runs when you spot a job posting. Tailors your CV, drafts your outreach email, and logs the role at the top of your tracker. | Tailored CV (Google Doc + 1-click PDF link), Gmail draft link, structured tracker row (`Interview Prep Status = Pending`). |
| **`deep-interview-prep`** | Runs on demand or sweeps your tracker for roles added today, yesterday, or marked `Pending`. | Multi-page 2-Hour Interview Prep Guide (Google Doc + 1-click PDF link), updates tracker row to `PDF Ready`. |

---

## 3-Step Quick Setup (Under 3 Minutes)

1. **Connect Google Workspace:** Make sure Google Drive, Docs, Sheets, and Gmail are enabled in your AI assistant. Both skills are sandboxed by instruction to work strictly inside your dedicated `Job Application Hub` folder.
2. **Install the Two Skills:** Open your Skills manager and create two skills using the files in this repo:
   - `skills/job-application-pack/SKILL.md`
   - `skills/deep-interview-prep/SKILL.md`
   *(Optional: You can also upload `templates/Job_Application_Tracker_Template.xlsx` to your `Job Application Hub` folder and save it as a Google Sheet named `Job Application Tracker`, or let Skill 1 auto-create it on your first run.)*
3. **Run Your First Application (Auto-Bootstrap):** Invoke `@job-application-pack` with any job description (or screenshot) and attach your current resume. On your first run, the skill automatically creates:
   - `Job Application Hub/` (main workspace folder)
   - `Job Application Hub/Base Resume/` (stores your base resume)
   - `Job Application Hub/Job Application Tracker` (`Applications` + `My Profile` tabs)

Every run after that is 100% automatic.

---

## Daily Usage Prompts

- **Apply to a new role:**
  > `@job-application-pack` *(paste job description text, link, or screenshot + recruiter email)*
- **Generate interview prep for all pending / today's tracker roles:**
  > `@deep-interview-prep Check my Job Application Tracker for any rows added today or with Interview Prep Status set to Pending and generate the prep guides.`
- **Update your resume or availability later:**
  > Drop your newest resume into `Job Application Hub / Base Resume` and update `My Profile` in `Job Application Tracker`. Both skills pick up your updates automatically on the next run.

---

## License

MIT License — free to use, customize, and share.
