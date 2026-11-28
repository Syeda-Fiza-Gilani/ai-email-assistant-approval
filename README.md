# 📧 AI Email Assistant with Human Approval (n8n + Gemini)

An n8n workflow that reads new Gmail emails, summarizes them with Google Gemini, and drafts a reply. Nothing is sent until I approve the draft through a review link. I built it to learn how to add a human approval step to an AI workflow.

<img width="1444" height="574" alt="Workflow screenshot" src="https://github.com/user-attachments/assets/9d73885c-4eeb-4f80-a1e0-0aa43fb01864" />

## How It Works      
1. The Gmail trigger picks up a new incoming email
2. The HTML body is converted to Markdown, which gives the AI cleaner text and uses fewer tokens
3. Gemini summarizes the email
4. A second Gemini step uses the summary and memory to draft a reply
5. An approval request with the draft is sent to me by email
6. If I approve it (`Approved == True`), Gmail sends the reply. Otherwise nothing is sent

## Built With
n8n, Google Gemini (LangChain nodes), Gmail API

## What I Learned
- Using two AI steps in a row: one to summarize, one to write the reply
- Adding a human-in-the-loop approval step before any action is taken
- Using conditional logic to control when an email is sent
- Connecting Gmail with OAuth2 credentials

## Setup
You'll need an n8n instance, a Google Gemini API key, and a Gmail OAuth2 credential.

```bash
git clone https://github.com/Syeda-Fiza-Gilani/ai-email-assistant-approval.git
```

1. In n8n, go to **Workflows > Import from File** and select the workflow JSON from the repo
2. Add your Gemini API key to the Gemini nodes
3. Connect your Gmail credential to the trigger and send nodes
4. Set the email address that receives approval requests
5. Activate the workflow and send yourself a test email
