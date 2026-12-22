---
name: deep-interview-prep
description: "Generate a thorough, multi-page 2-hour Basic-to-Advanced Interview Prep Guide as a Google Doc in Google Drive with a 1-click PDF download link, and update the Job Application Tracker row. Dynamically discovers the user's Drive workspace, base resume, and tracker with zero hardcoded personal details. Can read a pasted JD or scan the Job Application Tracker for rows added today, yesterday, or with Interview Prep Status set to Pending. Use whenever the user asks for interview prep, study guide, Q&A prep, or asks to generate prep for new or pending rows in their Job Application Tracker."
---

# Deep Interview Prep

Generate comprehensive, multi-page, Basic-to-Advanced 2-hour interview preparation guides tailored to a specific JD or to pending rows in the user's Job Application Tracker, saved as Google Docs in Drive with 1-click PDF download links. Designed to work dynamically for any user with zero hardcoded personal details.

## When to Use

- The user shares a JD or company/role name and asks for interview prep or a study guide.
- The user asks to check their Job Application Tracker for roles added today (00:00 to 23:59), yesterday, or any rows where `Interview Prep Status` is `Pending`, and generate interview prep for them.

## Folder Sandboxing Rule

Restrict all Google Drive reads, creations, and updates strictly to the user's dedicated job workspace folder (`Job Application Hub` or an existing `Interview Prep` folder). Never modify unrelated files elsewhere in Google Drive.

## Steps

1. **Discover the Workspace, Profile, and Base Resume Dynamically:**

   - Search Google Drive for a folder named `Job Application Hub` or `Interview Prep`. If neither exists, create `Job Application Hub` (and `Base Resume` subfolder).
   - Inside that workspace folder, locate the `Job Application Tracker` Google Sheet (if present) and read the `My Profile` tab for the user's name and current availability/overrides.
   - Locate and read the user's base resume:
     - If the user attached a resume in the current chat, use it.
     - Otherwise, search the `Base Resume` subfolder (falling back to the main workspace folder) for the most recently modified resume/CV file and read its full content.
   - Ground all scenario, architecture, and STAR model answers strictly in the verified projects and experience found in the user's base resume. Never invent employers, metrics, dates, or certifications.

2. **Identify Target Role(s) and JD Requirements:**

   - If the user provides a JD directly in the prompt, use it.
   - If the user asks to process rows from their tracker (e.g., today's rows from 00:00 to 23:59, yesterday's rows, or all `Pending` rows), read the `Applications` tab of `Job Application Tracker`.
   - Identify every matching row (matching the requested date window or `Interview Prep Status = Pending`) and extract `Company`, `Role`, `Job Description`, `Key Responsibilities`, `Required Skills`, `Experience & Key Requirements`, and `Compensation/Notes`.
   - If more than 2 rows are pending, confirm which 1 or 2 to start with so each guide remains deep and thorough.

3. **Create and Populate the Multi-Page Interview Prep Google Doc in Drive:**

   - Create an empty Google Doc inside the workspace folder titled `<Company> <Role> - 2-Hour Interview Prep Guide`.
   - Populate it with an in-depth, multi-page study guide (never a brief 1-page summary) structured into four comprehensive modules aligned to every skill and responsibility in the JD:
     - **Module 1 (0 to 30 min - Basic Fundamentals & Core Syntax):** High-frequency foundational questions, specific core functions/concepts relevant to the JD's tech stack, quick-reference comparison tables, and concrete code/formula examples.
     - **Module 2 (30 to 75 min - Intermediate Architecture, Integrations & Troubleshooting):** System design, integrations, APIs, security models, error handling, data modeling, and real-world troubleshooting scenarios.
     - **Module 3 (75 to 105 min - Advanced Governance, Scaling, ALM & Leadership):** Governance, deployment/CI-CD pipelines, performance tuning at scale, and technical leadership practices.
     - **Module 4 (105 to 120 min - Behavioral, Consulting & Stakeholder Scenarios):** Detailed STAR stories grounded strictly in verified projects from the user's base resume, stakeholder management scenarios, and smart questions to ask the interviewer.

4. **Build the 1-Click PDF Download Link:**

   - Using the Google Doc `id`, construct the direct PDF export link: `https://docs.google.com/document/d/<DOC_ID>/export?format=pdf`.

5. **Update the Job Application Tracker (if a matching row exists):**

   - Update the matching row on the `Applications` tab of `Job Application Tracker`:
     - `Interview Prep PDF Title & Drive URL`: `<Doc Title> - <Google Doc edit URL>`
     - `Interview Prep Status`: `PDF Ready`
     - `Interview Prep PDF Download Link`: `https://docs.google.com/document/d/<DOC_ID>/export?format=pdf`

6. **Deliver Clean Links to the User:**

   - Provide the Google Doc link (for editing or adding notes), the 1-click PDF download link (for easy reading/studying), and the updated tracker link.

## Gotchas

- Never hardcode any person's name, resume details, or Drive file IDs; always discover the workspace folder, `Job Application Tracker`, `My Profile` tab, and base resume dynamically.
- Never settle for a 1-page summary; explicitly write detailed, full-length answers, tables, and examples across all four modules.
- Always create the guide as a Google Doc in Drive first and expose the `/export?format=pdf` link so the user gets both editable Drive storage and instant PDF download without formatting truncation.
- Remind the user if they ask for automatic midnight background runs that skills run on-demand when invoked, so they can simply run `@deep-interview-prep check today's tracker rows` anytime.
