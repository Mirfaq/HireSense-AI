# 🤖 HireSense AI — Automated Resume Screening Workflow

An n8n workflow that automatically reads incoming job application emails, extracts the resume, evaluates it against a job description using an AI model, logs the result in a Google Sheet, and alerts HR when a strong candidate is found. 📩➡️📊

## ⚙️ How It Works

1. 📬 **Gmail Trigger** — Checks Gmail every hour for new emails with the subject "Application - AI Engineer" that contain an attachment.
2. 📋 **Get Row from Sheet** — Pulls the job description and HR email address from a Google Sheet.
3. ✏️ **Edit Fields** — Organizes that data (email subject, job description, HR email) into clean variables.
4. 📨 **Get Message** — Fetches the full email and downloads the resume attachment.
5. 📄 **Extract from File** — Extracts the text content from the resume PDF.
6. 🧠 **AI LLM Chain** — Sends the resume text and job description to an AI model (via OpenRouter), which acts as a recruiter and evaluates the candidate.
7. 🧾 **Edit Fields** — Parses the AI's JSON response.
8. 💾 **Append/Update Sheet** — Saves the candidate's evaluation (name, score, strengths, weaknesses) to a Google Sheet.
9. 🎯 **If Condition** — Checks whether the match score is above 80.
10. 📧 **Send Email** — If the score qualifies, sends an alert email to HR with the candidate's details.
11. ✅ **Mark as Read** — Marks the processed email as read.

## 📝 AI Evaluation Output

For each resume, the AI returns a structured JSON result:

```json
{
  "candidate_name": "",
  "sender_email": "",
  "match_score": 0,
  "recommendation": "Strong Hire | Hire | Consider | Reject",
  "strengths": [],
  "missing_requirements": [],
  "matched_skills": [],
  "summary": "",
  "reasoning": ""
}
```

**📊 Scoring guide:**
- 🟢 90–100: Excellent match, exceeds requirements
- 🟢 75–89: Strong match, suitable for interview
- 🟡 60–74: Partial match, backup option
- 🔴 Below 60: Not recommended

## 🔑 Requirements

- Gmail OAuth2 credential (for reading, sending, and marking emails)
- Google Sheets OAuth2 credential (for job info and results storage)
- OpenRouter API credential (for the AI model)
- A Google Sheet with two tabs:
  - One holding job description and HR email info
  - One for storing candidate evaluation results

## 🛠️ Customization

- Change the HR notification email in the "Send a message" node.
- Adjust the match score threshold (currently 80) in the "If" node.
- Update the job description directly in the Google Sheet — no workflow changes needed.
- Swap the AI model used in the "OpenRouter Chat Model" node.

## 👥 Credits

Built by **Nuaib** and **[Your Name]**. 🚀
