# Gmail Email Tracker with n8n

An automated email tracking workflow built with n8n that monitors incoming Gmail messages and records structured email information in Google Sheets.

## Overview

This project demonstrates how n8n can be used to automate email data collection without manually copying information from Gmail.

When a new email is received, the workflow automatically extracts relevant information and appends it to a Google Sheet.

## Workflow

Gmail Trigger → Google Sheets → Append Row

## Features

- Detects newly received Gmail messages
- Extracts sender information
- Extracts email subject
- Captures email preview/snippet
- Records Gmail message ID
- Formats the email date and time
- Automatically stores email information in Google Sheets
- Uses Gmail OAuth 2.0 authentication
- Uses Google Sheets for centralized email tracking

## Technologies

- n8n
- Gmail API
- Google Sheets API
- OAuth 2.0
- Git
- GitHub
- AWS EC2 (planned production deployment)

## Google Sheets Structure

| Date | Sender | Subject | Preview | Message ID | Status |
|---|---|---|---|---|---|
| Automatically generated | Gmail sender | Email subject | Email snippet | Gmail message ID | New |

## Example

When an email arrives:

**From:**
"Darla • Funnels Mastery Academy" <hello@digitallydarla.com>

**Subject:**
[3DFC] We're closing at 12 PM!

**Preview:**
Last chance to join! ...

**Message ID:**
19ff87aaab28d6c0

The workflow automatically adds the information to Google Sheets.

## Setup

1. Import `workflows/gmail-email-tracker.json` into n8n.
2. Create and configure a Gmail OAuth 2.0 credential.
3. Enable the Gmail API in Google Cloud.
4. Create and configure a Google Sheets credential.
5. Enable the Google Sheets API in Google Cloud.
6. Create a Google Sheet named `n8n Email Tracker`.
7. Create the required columns:
   - Date
   - Sender
   - Subject
   - Preview
   - Message ID
   - Status
8. Configure the Google Sheets node to append incoming email data.
9. Test the workflow by sending a new email.
10. Activate the workflow.

## Authentication

The workflow uses OAuth 2.0 to securely connect n8n with Google services.

The following Google services are required:

- Gmail API
- Google Sheets API

Credentials are configured separately in n8n and are not included in this repository.

## Security

No passwords, OAuth client secrets, access tokens, refresh tokens, or API keys are intentionally included in this repository.

Credentials must be configured separately in the n8n instance.

## Project Structure

n8n-gmail-email-tracker/
│
├── workflows/
│   └── gmail-email-tracker.json
│
├── .gitignore
│
└── README.md

## Current Status

**Development complete — local testing successful.**

The workflow has been tested locally and successfully receives Gmail messages and records the extracted information in Google Sheets.

Production deployment to a self-hosted n8n instance on AWS EC2 is planned.

## Future Improvements

Planned improvements include:

- Duplicate email detection
- Email categorization
- Error handling and notification
- Additional Gmail filters
- Production deployment using Docker
- HTTPS and custom n8n subdomain
- Automated backups
- Monitoring and logging

## Portfolio

This project is part of my n8n automation portfolio and demonstrates practical integration between Gmail, Google Sheets, OAuth 2.0, and workflow automation.
