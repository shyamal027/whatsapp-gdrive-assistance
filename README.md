# WhatsApp-Driven Google Drive Assistant (n8n Workflow)

## 📌 Overview
This project connects WhatsApp messages (via Twilio) to Google Drive actions using n8n. It supports listing, deleting, moving files and summarising documents.

## ⚙️ Setup Instructions

### 1. Twilio Sandbox for WhatsApp
- Visit https://www.twilio.com/console/sms/whatsapp/learn
- Join sandbox using the code provided
- Configure webhook URL to your n8n endpoint

### 2. Google Drive API
- Create credentials at https://console.cloud.google.com/
- Enable Google Drive API
- Use OAuth2 in n8n to authenticate

### 3. Environment Setup (via Docker)
```bash
cp .env-sample .env
docker-compose up -d
```

### 4. n8n Setup
- Import `workflow/whatsapp-gdrive-workflow.json` in n8n UI
- Connect OAuth and Twilio credentials

### 5. WhatsApp Command Syntax
- `LIST /ProjectX`
- `DELETE /ProjectX/report.pdf`
- `MOVE /ProjectX/report.pdf /Archive`
- `SUMMARY /ProjectX`

## 🧠 AI Summary
- Uses GPT-4o (OpenAI)
- Make sure to add your OpenAI API key in the environment variables

## 🔐 Safety & Logging
- Logs every action in a Google Sheet
- Asks confirmation for deletions

## 📁 Structure
- `workflow/`: JSON to import into n8n
- `scripts/`: Helper scripts (e.g., for token refresh)
- `docs/`: Any demo-related or extra docs

