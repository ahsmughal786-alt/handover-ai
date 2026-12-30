# 🤝 Handover AI

**A local-first project handover app: keep project documents and meeting decisions in one place, then ask questions and get answers with sources.**

[![CI](https://github.com/ahsmughal786-alt/handover-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/ahsmughal786-alt/handover-ai/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/UI-React%20%2B%20TypeScript-61DAFB?logo=react&logoColor=black)
![Electron](https://img.shields.io/badge/Desktop-Electron-47848F?logo=electron&logoColor=white)
![Local AI](https://img.shields.io/badge/AI-runs%20locally-black)

> ⭐ If this project helps you or gives you ideas, please give it a star.

## Why?

When someone leaves a team, knowledge leaves with them. Handover AI collects documents and reviewed meeting notes per project, so the next person can ask questions instead of hunting through folders. Project data stays on your own machine by default.

## ✨ Features

- 📄 **Documents** - upload PDF, DOCX, XLSX or TXT, with text preview and version history
- ✅ **Approvals** - employee replace/delete requests wait for a project manager's review
- 🎙️ **Meetings** - upload audio, transcribe locally, review the extracted decisions and tasks
- 💬 **Project chat** - follow-up questions, source excerpts and page or meeting references
- 📝 **Handover summaries** - manual or AI-assisted drafts, reviewed before publishing
- 🔔 **Notifications and activity log**
- 🔐 **Role-based access** - Admin, Project Manager and Employee, enforced on the server
- 🖥️ **Web or desktop** - use the browser or the optional Electron window

## 🧱 Architecture

```mermaid
flowchart LR
  UI[React UI / Electron] --> API[FastAPI]
  API --> DB[(PostgreSQL or SQLite)]
  API --> VS[(ChromaDB)]
  API --> LLM[Ollama qwen2.5:3b]
  API --> STT[faster-whisper]
```

| Layer | Technology |
| --- | --- |
| Interface | React, TypeScript, Vite |
| Desktop | Electron |
| API and data | FastAPI, Pydantic, SQLAlchemy |
| Database | PostgreSQL (SQLite for evaluation and tests) |
| Retrieval (RAG) | LlamaIndex, ChromaDB, BAAI/bge-small-en-v1.5 |
| Language model | Ollama, qwen2.5:3b |
| Transcription | faster-whisper |

## 🚀 Quick start (Windows)

You need Python 3.12 (or 3.11), Node.js 22.12+ or 24 LTS, and for the full setup PostgreSQL and [Ollama](https://ollama.com). No Docker required.

```powershell
git clone https://github.com/ahsmughal786-alt/handover-ai.git
cd handover-ai
Set-ExecutionPolicy -Scope Process Bypass

# Small first run: SQLite, demo accounts, no AI models
.\setup.ps1 -SQLite -Demo
.\start.ps1
```

Full setup with PostgreSQL, local AI and the desktop window:

```powershell
.\setup.ps1 -Demo -InstallAI -DownloadModels -Desktop
.\start.ps1 -Desktop
```

Open http://127.0.0.1:8000 (API docs at /docs). Stop with `.\stop.ps1`. Details are in the [Windows setup guide](docs/SETUP_WINDOWS.md).

## 👤 Demo accounts

Created only when setup is run with `-Demo`. Use them with fictional data only.

| Role | Username | Password |
| --- | --- | --- |
| Administrator | `demo.admin` | `HandoverDemo!2026` |
| Project manager | `demo.pm` | `HandoverDemo!2026` |
| Employee | `demo.employee` | `HandoverDemo!2026` |

## Run with Docker Compose

Three containers: PostgreSQL, the FastAPI backend and an Nginx frontend. The local AI models are not included in these images.

    cp .env.docker.example .env   # then change the values
    docker compose up -d --build

Open http://localhost:8080. Stop with docker compose down. The Docker Compose Pipeline workflow builds and tests this on every push to main.

## 🧪 Tests and CI

```powershell
cd backend
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest
```

GitHub Actions runs the backend tests on Python 3.11 and 3.12 and builds the frontend.

## 📚 Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Architecture](docs/ARCHITECTURE.md)
- [AI design](docs/AI_DESIGN.md)
- [API contract](docs/API_CONTRACT.md)
- [Demo walkthrough](docs/DEMO_GUIDE.md)
- [CI](docs/CI.md) and [Deployment](docs/DEPLOY.md)

## 🤝 Contributing

Ideas, bug reports and pull requests are welcome. Please open an issue first for larger changes.
