# MetaMentor AI Workspace — Complete Setup Guide

## Prerequisites

Install these before starting:

| Tool | Version | Install |
|------|---------|---------|
| Python | 3.11+ | https://python.org |
| Node.js | 18+ | https://nodejs.org |
| PostgreSQL | 15+ | https://postgresql.org |
| Redis | 7+ | https://redis.io |
| Git | any | https://git-scm.com |

---

## Step 1 — Project Structure

After extracting, your folder should look like this:

```
metamentor/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── .env.example
│   ├── core/
│   │   ├── config.py
│   │   ├── database.py
│   │   └── websocket_manager.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── task.py
│   │   ├── meeting.py
│   │   ├── risk.py
│   │   ├── knowledge.py
│   │   └── team_member.py
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── meeting_agent.py
│   │   ├── task_agent.py
│   │   ├── knowledge_agent.py
│   │   ├── risk_agent.py
│   │   └── manager_agent.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes.py
│   └── services/
│       ├── agent_orchestrator.py
│       ├── gemini_client.py
│       └── vector_store.py
└── frontend/
    ├── package.json
    ├── next.config.js
    ├── tailwind.config.js
    ├── tsconfig.json
    └── src/
        ├── app/
        │   ├── layout.tsx
        │   ├── page.tsx
        │   └── globals.css
        ├── components/
        │   ├── shared/
        │   ├── dashboard/
        │   ├── upload/
        │   ├── tasks/
        │   ├── risks/
        │   ├── ask/
        │   ├── knowledge/
        │   ├── team/
        │   └── reports/
        ├── hooks/
        ├── lib/
        ├── store/
        └── types/
```

---

## Step 2 — PostgreSQL Setup

### On Ubuntu/Debian:
```bash
sudo apt update && sudo apt install postgresql postgresql-contrib -y
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### On macOS (Homebrew):
```bash
brew install postgresql@15
brew services start postgresql@15
```

### On Windows:
Download from https://postgresql.org/download/windows/ and run the installer.

### Create database and user:
```sql
-- Open psql as superuser
sudo -u postgres psql        # Linux
psql postgres                # macOS/Windows

-- Run these commands:
CREATE USER metamentor WITH PASSWORD 'metamentor';
CREATE DATABASE metamentor OWNER metamentor;
GRANT ALL PRIVILEGES ON DATABASE metamentor TO metamentor;
\q
```

---

## Step 3 — Redis Setup

### On Ubuntu/Debian:
```bash
sudo apt install redis-server -y
sudo systemctl start redis-server
sudo systemctl enable redis-server
# Test: redis-cli ping  → should return PONG
```

### On macOS:
```bash
brew install redis
brew services start redis
```

### On Windows:
Download from https://github.com/microsoftarchive/redis/releases
or use WSL2 with Ubuntu.

---

## Step 4 — Backend Setup

```bash
# Navigate to backend
cd metamentor/backend

# Create virtual environment
python -m venv venv

# Activate it
# Linux/macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy and configure environment
cp .env.example .env
```

### Edit `.env`:
Open `.env` in any editor and set:

```env
DATABASE_URL=postgresql+asyncpg://metamentor:metamentor@localhost:5432/metamentor
REDIS_URL=redis://localhost:6379
GOOGLE_API_KEY=your-actual-gemini-api-key   # Get from https://aistudio.google.com/
SECRET_KEY=any-long-random-string-here
DEBUG=true
```

**Getting Gemini API Key:**
1. Go to https://aistudio.google.com/
2. Click "Get API Key" → "Create API Key"
3. Copy and paste into `.env`

> **Note:** If you skip the API key, the app still works with realistic demo responses.

---

## Step 5 — Start the Backend

```bash
# Make sure you're in backend/ with venv activated
cd metamentor/backend
source venv/bin/activate   # or venv\Scripts\activate on Windows

# Start FastAPI server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

You should see:
```
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     Started reloader process
INFO:     Application startup complete.
```

### Verify it works:
Open http://localhost:8000/docs in your browser — you'll see the Swagger UI with all API routes.

---

## Step 6 — Seed Demo Data

In a **new terminal** (keep the backend running):

```bash
curl -X POST http://localhost:8000/api/v1/seed
```

Or open http://localhost:8000/docs, find `/api/v1/seed`, click "Try it out" → "Execute".

You should get: `{"status":"seeded","message":"Demo data loaded successfully"}`

This loads:
- 3 team members (Rahul, Priya, Sam)
- 7 tasks with priorities
- 3 active risks
- 3 knowledge base entries

---

## Step 7 — Frontend Setup

```bash
# New terminal
cd metamentor/frontend

# Install Node dependencies (takes 1-2 min)
npm install

# Verify .env.local exists (it should already)
cat .env.local
# Should show:
# NEXT_PUBLIC_API_URL=http://localhost:8000
# NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

---

## Step 8 — Start the Frontend

```bash
# Still in metamentor/frontend/
npm run dev
```

You should see:
```
▲ Next.js 14.2.3
- Local:  http://localhost:3000
- Ready in 2.1s
```

Open http://localhost:3000 — MetaMentor is running! 🎉

---

## Step 9 — ChromaDB Setup (Optional — for semantic search)

ChromaDB enables the semantic search feature in the Knowledge Base.

```bash
# In a new terminal, with venv activated
cd metamentor/backend
source venv/bin/activate

# Start ChromaDB server
chroma run --host localhost --port 8001 --path ./chroma_data
```

If ChromaDB is not running, the app falls back gracefully — everything else still works.

---

## Running All Services Summary

You need **3 terminals** open:

| Terminal | Command | Port |
|----------|---------|------|
| Terminal 1 | `cd backend && uvicorn main:app --reload` | 8000 |
| Terminal 2 | `cd frontend && npm run dev` | 3000 |
| Terminal 3 (optional) | `chroma run --port 8001` | 8001 |

PostgreSQL and Redis should be running as system services.

---

## Demo Flow for Judges

### Step 1 — Show Dashboard
- Open http://localhost:3000
- Point out the live stats, 5 agent cards, task list, risk radar

### Step 2 — Upload a Meeting Transcript
Create a file `test-meeting.txt` with this content:
```
Sprint 15 Planning Meeting - June 4, 2026
Participants: Rahul, Priya, Sam, Manager

Discussed:
- Auth token bug is blocking Project Titan. Rahul needs to fix it urgently.
- Decided: Use JWT refresh tokens for all auth flows.
- Priya will redesign the onboarding flow. Target: reduce steps from 7 to 3.
- Sam to update API v2 documentation this week.
- Next sprint: implement payment module. Sam to write unit tests.
- Action: Rahul to interview backend candidate on Friday.

Risks:
- Project Titan is 4 days behind schedule.
- Rahul is handling too many tasks.
```

- Click **Upload & Process** in the sidebar
- Drop `test-meeting.txt` into the upload zone
- Click **Run All Agents**
- Watch all 5 agents light up in real-time ✦

### Step 3 — Ask the Digital Twin
- Click **Ask AI**
- Try: "What are the biggest risks this week?"
- Try: "Why is Project Titan delayed?"
- Try: "Which employee is overloaded?"

### Step 4 — Show Risk Radar + AI Negotiation
- Click **Risk Radar**
- Show the overload alert for Rahul
- Click **Accept AI Rebalance** — watch it move the task to Priya

### Step 5 — Generate Manager Report
- Click **Manager Report**
- Click **Refresh Report**
- Show the velocity chart + recommendations

---

## Troubleshooting

### Backend won't start
```bash
# Check Python version
python --version  # needs 3.11+

# Check PostgreSQL is running
sudo systemctl status postgresql   # Linux
brew services list | grep postgresql  # macOS

# Check database connection
psql -U metamentor -d metamentor -h localhost -c "SELECT 1"
```

### "Connection refused" errors in frontend
```bash
# Make sure backend is running
curl http://localhost:8000/health
# Should return: {"status":"ok","timestamp":"..."}
```

### asyncpg not found / import errors
```bash
cd backend
source venv/bin/activate
pip install -r requirements.txt --force-reinstall
```

### CORS errors in browser
Check that `CORS_ORIGINS` in `.env` includes `http://localhost:3000`.

### Tasks/Risks empty after seeding
```bash
# Re-run seed
curl -X POST http://localhost:8000/api/v1/seed

# Check DB directly
psql -U metamentor -d metamentor -c "SELECT COUNT(*) FROM tasks;"
```

---

## Production Deployment

### Backend → Render.com
1. Push to GitHub
2. Create new Web Service on Render
3. Set build command: `pip install -r requirements.txt`
4. Set start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add environment variables from `.env`

### Frontend → Vercel
1. Push frontend to GitHub
2. Import project on vercel.com
3. Set `NEXT_PUBLIC_API_URL` to your Render backend URL
4. Set `NEXT_PUBLIC_WS_URL` to `wss://your-backend.onrender.com`
5. Deploy

### Database → Supabase (free tier)
1. Create project on supabase.com
2. Copy the connection string (pooler mode)
3. Replace `DATABASE_URL` in Render environment variables

---

## Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 + TypeScript + Tailwind CSS |
| State | Zustand |
| Real-time | WebSocket (native FastAPI) |
| Backend | FastAPI + Python 3.11 |
| Database | PostgreSQL 15 + SQLAlchemy 2 (async) |
| Vector DB | ChromaDB (semantic search) |
| AI | Gemini 2.0 Flash |
| Cache/Queue | Redis |
| Deploy: FE | Vercel |
| Deploy: BE | Render |
