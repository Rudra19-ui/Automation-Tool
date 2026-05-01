# Running the Project (Frontend + Backend)

This guide explains how to run both services locally.

## Prerequisites

- Python 3.10+
- Node.js 18+ and npm

## 1) Run Backend (Django)

Open a terminal in the project root, then run:

```bash
cd backend
python -m venv .venv
```

Activate virtual environment:

- Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

- macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies and start backend:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Backend runs at:

- `http://127.0.0.1:8000`

### Backend `.env`

Create `backend/.env` with:

```env
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
OPENAI_API_KEY=your-openai-key
```

`OPENAI_API_KEY` is optional if you do not use AI features.

## 2) Run Frontend (React + Vite)

Open a second terminal in the project root:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at:

- `http://localhost:5173`

## 3) Important Notes

- Keep backend and frontend running in separate terminals.
- Start backend first, then frontend.
- Frontend API requests are proxied to backend (`127.0.0.1:8000`).

## 4) Quick Start (after first-time setup)

Terminal 1:

```bash
cd backend
.\.venv\Scripts\Activate.ps1
python manage.py runserver
```

Terminal 2:

```bash
cd frontend
npm run dev
```
