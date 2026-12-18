---
title: Job Application Outreach Agent
emoji: 🎯
colorFrom: indigo
colorTo: purple
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: Paste a JD, AI finds and emails top 10 hiring contacts
python_version: "3.10"
---

# Job Application Outreach Agent

Gradio and n8n agent finding hiring contacts from a job description and sending personalized outreach emails.

**Status:** Working prototype | **Stack:** Python, Gradio, n8n | **Run:** `python app.py`

[What It Does](#what-it-does) · [Workflow Architecture](#workflow-architecture) · [Contact Priority Scoring](#contact-priority-scoring) · [Project Structure](#project-structure)

## What It Does

* **Job parsing**: Extracts company, domain, role, and team from a pasted job description with GPT 4o mini
* **Contact search**: Queries Apollo.io for hiring managers, recruiters, and engineering leads at the company
* **Ranking**: Scores contacts by title priority and keeps the top ten with verified email addresses
* **Outreach**: Drafts a personal subject line and opening per contact, attaches the resume PDF, and sends by SMTP
* **Summary**: Returns the contacts reached with titles and subject lines

## Workflow Architecture

The Gradio app posts the job description and resume to an n8n webhook. The workflow searches for contacts, ranks them, drafts email text, and sends each message with the resume attached.

```mermaid
flowchart TD
    A[Gradio Webhook Post] --> B[Extract Company Info]
    B --> C[Search Apollo Contacts]
    C --> D[Rank Top Ten]
    D --> E[Draft Personal Email Text]
    E --> F[Attach Resume PDF]
    F --> G[Send by SMTP]
    G --> H[Summarize Results]
```

## Contact Priority Scoring

| Priority | Title match | Score |
| --- | --- | --- |
| Highest | Hiring manager | 10 |
| High | Recruiter or talent acquisition | 9 |
| High | VP engineering or head of engineering | 8 |
| Medium | Director of engineering or director of AI | 7 |
| Medium | Engineering manager or ML manager | 7 |
| Lower | Technical lead | 5 |
| Lowest | Other titles | 2 |

## Setup

* **Install**: Run `pip install -r requirements.txt`
* **Secrets**: Add `OPENAI_API_KEY` and `APOLLO_API_KEY` in the Hugging Face Space settings
* **Mail setup**: Configure the SMTP credential in n8n with your own mailbox settings
* **Workflow**: Activate the n8n workflow so the webhook accepts posts from the app
* **Run locally**: Run `python app.py`

## Project Structure

```text
job-outreach-agent/
  app.py
  requirements.txt
  README.md
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
