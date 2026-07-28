# 🤖 AI Smart Receptionist

An AI-powered virtual receptionist built with **n8n**, **Groq AI**, **Google Workspace**, and **Telegram Bot**.

## 🚀 Features

- 🤖 AI Receptionist
- 💬 Conversation Memory
- 📋 Customer Lead Qualification
- 📊 Google Sheets CRM
- 📅 Google Calendar Appointment Booking
- 📧 Gmail Notification
- 📱 Telegram Notification
- 🔄 Structured JSON Response
- ⚠️ Error Handling
- 🌐 Webhook API Integration

---

## 🏗️ Workflow Architecture

```text
Webhook Trigger
      │
Normalize Input
      │
AI Receptionist Agent
      │
Prepare CRM & Notification Data
 ├──────────────┬──────────────┬─────────────┐
 │              │              │             │
 ▼              ▼              ▼             ▼
Google CRM  Appointment?    Gmail      Telegram
                 │
          ┌──────┴──────┐
          ▼             ▼
   Google Calendar    Skip
          │
          ▼
   Respond Success
```

---

## 🛠️ Tech Stack

- n8n
- Groq AI
- Google Sheets API
- Google Calendar API
- Gmail API
- Telegram Bot API
- Webhooks

---

## 📌 Workflow

1. Customer sends a request.
2. AI understands the intent.
3. Lead is qualified.
4. Customer data is stored in Google Sheets.
5. Appointment is created (if needed).
6. Gmail notification is sent.
7. Telegram notification is sent.
8. JSON response is returned.

---

## 📷 Screenshots

(Add screenshots after uploading them.)

---

## 👨‍💻 Author

**Bhabotos Kumar**

LinkedIn: https://www.linkedin.com/in/bhabotos-kumar-bd/
