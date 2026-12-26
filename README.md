# AI-Powered Student Query Assistant

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?logo=vercel)](https://ai-powered-student-query-assistant-zeta.vercel.app/)

A full-stack AI technical tutor for students preparing for software developer placement interviews. The lightweight web frontend collects a student's name and technical question, sends it to a published **n8n** workflow webhook powered by **Groq (`qwen/qwen3.8-27b`)** with an **NVIDIA Nemotron** fallback model, logs every Q&A pair to **Google Sheets**, and returns a structured, beginner-friendly explanation.

**Live App:** [https://ai-powered-student-query-assistant-zeta.vercel.app/](https://ai-powered-student-query-assistant-zeta.vercel.app/)

**Tech Stack:** HTML5 · CSS3 · Vanilla JavaScript · n8n · Groq (`qwen/qwen3.8-27b`) · NVIDIA Nemotron · Google Sheets · Vercel

---

## Architecture

```mermaid
flowchart LR
    A["Frontend UI<br/>(HTML / CSS / JS on Vercel)"] -->|POST JSON + CORS| B["n8n Webhook<br/>(/webhook/...)"]
    B --> C["Basic LLM Chain<br/>(Structured Tutor Prompt)"]
    C -->|Primary Model| D["Groq Chat Model<br/>(qwen/qwen3.8-27b)"]
    C -->|Fallback Model| E["NVIDIA Nemotron<br/>Chat Model"]
    C --> F["Google Sheets<br/>(Append Row)"]
    F --> G["Respond to Webhook<br/>(JSON Answer)"]
    G --> A
```

### How It Works

1. **Frontend (`frontend/`)**: Validates `studentName` and `question`, disables the submit button while processing, and sends a `POST` request with `Content-Type: application/json` to the configured `WEBHOOK_URL`.
2. **Webhook Trigger (`n8n`)**: Receives `{ studentName, question }` and responds to CORS preflight (`OPTIONS`) and `POST` requests.
3. **Basic LLM Chain**: Formats the student's question into a 5-part placement-prep tutor prompt:
   1. Concept explanation in simple English
   2. Practical real-world example
   3. Simple code example (if programming-related)
   4. Brief code walkthrough
   5. Commonly asked interview question on the topic
   - Uses **Groq (`qwen/qwen3.8-27b`)** as the primary LLM and **NVIDIA Nemotron** as the automatic fallback.
4. **Google Sheets Logging**: Appends `Student Name`, `Question`, `AI Response`, and `Status: Completed` to the tracking spreadsheet.
5. **Webhook Response**: Returns `{ status, studentName, question, answer }` to the frontend for display.

---

## Screenshots

### Frontend — Question Form
![Frontend Home](docs/screenshots/frontend-home.png)

### Frontend — Live AI-Generated Answer
![Frontend Result](docs/screenshots/frontend-result.png)

### Backend — Published n8n Workflow
![n8n Workflow](docs/screenshots/n8n-workflow.png)

---

## Project Structure

```text
AI-Powered-Student-Query-Assistant/
├── frontend/
│   ├── index.html               # Student query form & answer display
│   ├── style.css                # Responsive card layout styling
│   ├── script.js                # Form validation, webhook POST & error handling
│   └── config.example.js        # Runtime config template
├── workflow/
│   └── ai-powered-student-query-assistant.json   # Sanitized n8n workflow export
├── docs/
│   └── screenshots/
│       ├── frontend-home.png
│       ├── frontend-result.png
│       └── n8n-workflow.png
├── scripts/
│   └── build-config.mjs         # Injects WEBHOOK_URL into frontend/config.js
├── .env.example                 # Environment variable template
├── .gitignore                   # Ignores .env, generated config.js, .vercel, etc.
├── package.json                 # Local build & dev scripts
├── vercel.json                  # Vercel build & static output configuration
└── README.md
```

---

## API Contract

### Request (`POST` to `WEBHOOK_URL`)

```json
{
  "studentName": "Anand",
  "question": "What is a REST API and why is it used?"
}
```

### Response (`200 OK`)

```json
{
  "status": "success",
  "studentName": "Anand",
  "question": "What is a REST API and why is it used?",
  "answer": "..."
}
```

---

## Local Development Setup

### Prerequisites
- **Node.js** `>= 18`
- **Python 3** (or any static file server)
- A published **n8n** workflow instance (or import the included workflow JSON)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/AnandKumar56/AI-Powered-Student-Query-Assistant.git
   cd AI-Powered-Student-Query-Assistant
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set your n8n production webhook URL:
   ```env
   WEBHOOK_URL=https://your-n8n-domain/webhook/your-webhook-id
   ```

3. **Generate frontend config & start local server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:5173/index.html](http://localhost:5173/index.html) in your browser.

---

## n8n Backend Setup

1. Open your n8n workspace and click **Import from File**.
2. Select `workflow/ai-powered-student-query-assistant.json`.
3. Configure credentials in n8n for:
   - **Groq Chat Model** (`groqApi`)
   - **NVIDIA Nemotron Chat Model** (`nvidiaApi` fallback)
   - **Google Sheets** (`googleSheetsOAuth2Api`) and select your target spreadsheet (`Student Name`, `Question`, `AI Response`, `Status` columns)
4. Ensure **CORS** is enabled for your frontend domain (or `*` via reverse proxy / n8n webhook options) supporting `OPTIONS` and `POST` with `Content-Type` header.
5. **Publish/Activate** the workflow and copy the **Production Webhook URL** into your `.env` / Vercel Environment Variables.

---

## Deploying Frontend to Vercel

This repository includes `vercel.json`, which runs `node scripts/build-config.mjs` and serves `frontend/` as the output directory.

1. Import **`AnandKumar56/AI-Powered-Student-Query-Assistant`** in [Vercel](https://vercel.com/new).
2. Expand **Environment Variables**, enter:
   - **Key:** `WEBHOOK_URL`
   - **Value:** `https://your-n8n-domain/webhook/your-webhook-id`
   - Click **Add** / **Save** so the variable is stored before deploying.
3. Keep the default Root Directory (`./`) — `vercel.json` handles the build and output path automatically.
4. Click **Deploy**.

> **Live Deployment:** [https://ai-powered-student-query-assistant-zeta.vercel.app/](https://ai-powered-student-query-assistant-zeta.vercel.app/)
