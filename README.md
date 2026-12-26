# AI-Powered Student Query Assistant

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?logo=vercel)](https://ai-powered-student-query-assistant-zeta.vercel.app/)

A full-stack AI technical tutor for students preparing for software developer placement interviews. The lightweight web frontend collects a student's name and technical question, sends it to a published **n8n** workflow webhook powered by **Groq (`qwen/qwen3.8-27b`)** with an **NVIDIA Nemotron** fallback model, logs every Q&A pair to **Google Sheets**, and returns a structured, beginner-friendly explanation.

**Live App:** [https://ai-powered-student-query-assistant-zeta.vercel.app/](https://ai-powered-student-query-assistant-zeta.vercel.app/)

**Tech Stack:** HTML5 · CSS3 · Vanilla JavaScript · `marked` + `DOMPurify` · n8n · Groq (`qwen/qwen3.8-27b`) · NVIDIA Nemotron · Google Sheets · Vercel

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

1. **Frontend (`frontend/`)**: Validates `studentName` and `question`, disables the submit button while processing, sends a `POST` request (`Content-Type: application/json`) with a 60s timeout to `WEBHOOK_URL`, and renders the AI response using sanitized Markdown (`marked` + `DOMPurify`, with a plain-text fallback).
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

## Deployment

- **Frontend (Vercel):** Auto-deployed from `main` to [ai-powered-student-query-assistant-zeta.vercel.app](https://ai-powered-student-query-assistant-zeta.vercel.app/). During build, `vercel.json` runs `node scripts/build-config.mjs` to inject the `WEBHOOK_URL` environment variable into `frontend/config.js` and serves `frontend/` as static output.
- **Backend (n8n):** Hosted on a published n8n workflow (`POST` webhook with CORS enabled for browser requests), connected to Groq (`qwen/qwen3.8-27b`), NVIDIA Nemotron fallback, and Google Sheets.

---

## Run Locally / Self-Host

### Prerequisites
- **Node.js** `>= 18`
- **Python 3** (or any static file server)
- An **n8n** instance (if hosting your own backend copy)

### 1. Local Frontend Setup

```bash
git clone https://github.com/AnandKumar56/AI-Powered-Student-Query-Assistant.git
cd AI-Powered-Student-Query-Assistant
cp .env.example .env
# Set WEBHOOK_URL in .env, then build config & serve frontend/:
npm run dev
```

Open [http://localhost:5173/index.html](http://localhost:5173/index.html).

### 2. Self-Host Backend (n8n)

1. Import `workflow/ai-powered-student-query-assistant.json` into n8n.
2. Attach your **Groq**, **NVIDIA Nemotron**, and **Google Sheets** (`Student Name`, `Question`, `AI Response`, `Status` columns) credentials.
3. Enable CORS (`OPTIONS` + `POST` with `Content-Type`) for your frontend origin, publish the workflow, and use its Production Webhook URL as `WEBHOOK_URL`.

### 3. Deploy Your Own Fork to Vercel

1. Fork this repository and import your fork in [Vercel](https://vercel.com/new).
2. Under **Environment Variables**, add `WEBHOOK_URL`, click **Add / Save**, and click **Deploy** (`vercel.json` handles build and output configuration automatically).
