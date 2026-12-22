---
name: job-application-pack
description: "Turn any job description (text, link, or screenshot) with a recruiter email into a tailored ATS-friendly CV saved as a Google Doc in Google Drive with a 1-click PDF download link, a short Gmail draft ready to send, and a logged row at the top of the Job Application Tracker Google Sheet. Automatically sets up the user's Drive workspace, Base Resume folder, and tracker on first use. Use whenever the user shares a job description, job screenshot, recruiter email, or asks to apply to a role, tailor their CV, draft an application email, or log a job in their tracker."
---

# Job Application Pack

Automate the first half of any user's job application workflow: turn a job description (JD) and recruiter email into a tailored CV in Google Drive (with a 1-click PDF download link), a saved Gmail draft, and a new row at the top of the Job Application Tracker. Designed to work dynamically for any user with zero hardcoded personal details.

## When to Use

- The user shares a job description (text, link, or screenshot) and/or recruiter email.
- The user asks to apply to a role, tailor their CV/resume, draft an application outreach email, or log a new role in their Job Application Tracker.

## Folder Sandboxing Rule

Restrict all Google Drive reads, creations, and updates strictly to the user's dedicated job workspace folder (`Job Application Hub` or an existing `Interview Prep` folder). Never modify unrelated files elsewhere in Google Drive.

## Steps

Execute these steps in order using the actual Google Drive, Google Docs, Gmail, and Google Sheets tools:

1. **Discover or Auto-Bootstrap the Workspace (First-Run Setup):**

   - Search Google Drive for a folder named `Job Application Hub` or `Interview Prep`.
   - If neither exists, create a folder named `Job Application Hub` and create a `Base Resume` subfolder inside it.
   - Inside that workspace folder, search for a Google Sheet named `Job Application Tracker`.
   - If `Job Application Tracker` does not exist, create it with two tabs:
     - `Applications`: Summary KPI row at top + structured table with columns `Date`, `Company`, `Role`, `Job Description`, `Key Responsibilities`, `Required Skills`, `Experience & Key Requirements`, `Location/Work Mode`, `Compensation/Notes`, `Recruiter Email`, `Gmail Compose Link`, `Tailored CV PDF Title`, `Interview Prep PDF Title & Drive URL`, `Status` (dropdown: `Draft Ready - Attach CV & Send`, `Applied`, `Interviewing`, `Offer`, `Rejected`), `CV PDF Download Link`, `Interview Prep Status` (dropdown: `Pending`, `Doc In Progress`, `Doc Ready`, `PDF Ready`), and `Interview Prep PDF Download Link`.
     - `My Profile`: Key-value table with fields `Full Name`, `Email`, `Notice Period / Availability`, `LinkedIn URL`, `Target Preferences`, and `Base Resume File`.

2. **Load Candidate Profile & Base Resume Dynamically:**

   - Read the `My Profile` tab from `Job Application Tracker` to get the user's current name, notice period/availability, LinkedIn URL, and preferences.
   - Locate the user's base resume:
     - If the user attached a resume in the current chat, use that file (and upload/save a copy to the `Base Resume` subfolder if it exists).
     - Otherwise, search the `Base Resume` subfolder (falling back to the main workspace folder) for the most recently modified resume/CV file and read its full content.
   - **First-Run Onboarding Pause:** If no base resume is found in Drive or chat, OR if `My Profile` is still empty, ask the user once to attach their base resume and share any quick overrides (Notice Period / Availability, LinkedIn URL, Target Preferences). Once provided, save the resume in `Base Resume`, populate `My Profile`, and proceed.

3. **Duplicate Application Guard:**

   - Check the `Applications` tab to see if the same `Company` and `Role` already exist. If a duplicate is found, mention it briefly and ask whether to proceed with a fresh entry or update the existing one.

4. **Create the Tailored CV as a Google Doc in Drive (with 1-Click PDF Download Link):**

   - Create an empty Google Doc inside the workspace folder titled `<Full Name> - <Company> <Role> - CV`.
   - Populate it with a clean, ATS-friendly CV tailored specifically to the JD keywords using strictly verified experience, projects, education, and certifications from the base resume. Never invent metrics, dates, or credentials.
   - Display the user's `Notice Period / Availability` and `LinkedIn URL` from `My Profile` in the header (when present).
   - Construct the 1-click PDF download URL: `https://docs.google.com/document/d/<DOC_ID>/export?format=pdf`.

5. **Save a Short Interest Draft in Gmail:**

   - Create a Gmail draft addressed to the recruiter email from the JD (if missing, omit `to`).
   - Keep the email body under 150 words, plain text only, tailored to the JD, highlighting the user's availability and LinkedIn URL from `My Profile`.
   - Capture the returned `viewUrl` so the user has a 1-click link directly to the saved Gmail draft.

6. **Log the Role at the Top of the Job Application Tracker (Newest First):**

   - Insert a new row at the very top of the data table on the `Applications` tab (immediately below the header row, shifting existing entries down) so the newest application is always row #1.
   - Capture every detail mentioned in the JD or screenshot across all columns (`Date`, `Company`, `Role`, `Job Description`, `Key Responsibilities`, `Required Skills`, `Experience & Key Requirements`, `Location/Work Mode`, `Compensation/Notes`, `Recruiter Email`, `Gmail Compose Link`, `Tailored CV PDF Title`, `Interview Prep PDF Title & Drive URL`, `Status`, `CV PDF Download Link`, `Interview Prep Status`, `Interview Prep PDF Download Link`).
   - Keep the newly inserted row at a fixed, compact row height (around 45px) and preserve fixed column widths (~220px for long-text JD columns) so long text never elongates the sheet.
   - Ensure summary KPI formulas and dropdown data validation continue to cover the newly inserted top row.

7. **Present Clean Action Links:**

   - Share the Google Doc CV link and its 1-click PDF download link, the 1-click Gmail draft link, and the updated Job Application Tracker link.

## Gotchas

- Never hardcode any person's name, resume text, or Drive file IDs; always discover the workspace folder, `Job Application Tracker`, `My Profile` tab, and base resume dynamically.
- Always insert new job entries at the top of the table (right below the header row) with fixed compact row height.
- Never generate a local HTML/markdown placeholder instead of creating the real Google Doc in Drive, Gmail draft, and Sheet row.
- Keep this skill focused on application assets only; let `deep-interview-prep` generate the multi-page interview prep guide separately.
