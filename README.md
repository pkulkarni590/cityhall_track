# Innovation Team Memphis — Project Management Portal

A premium, full-stack project management portal built for Innovation Team Memphis.

## Tech Stack

- **Frontend**: React 18, Vite, Tailwind CSS, Framer Motion, @dnd-kit, Recharts
- **Backend**: Python Flask, SQLAlchemy, Flask-JWT-Extended, bcrypt
- **Database**: SQLite for local dev; set `DATABASE_URL` to Postgres in production (required on Vercel — see below)

## Features

- 🔐 JWT authentication with role-based access (Director, Manager, Team Member, Viewer)
- 📊 Dashboard with project stats and activity feed
- 📁 Full project CRUD with status, priority, progress tracking
- 🗂 Drag-and-drop Kanban board (To Do → In Progress → Review → Done)
- 👥 Team directory with workload view
- 📎 Document upload and management per project
- 📈 Reports with charts, Gantt timeline, PDF export
- 🔔 In-app notifications
- 🌙 Dark/Light mode toggle
- 📋 Audit log (Director only)
- ⏱ Auto-logout after 30 minutes of inactivity

## Quick Start

### Prerequisites
- Python 3.9+
- Node.js 18+

### Backend Setup

```bash
cd cityhall_track

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start the server
python app.py
```

Backend runs on **http://localhost:5001**

### Frontend Setup

```bash
cd cityhall_track/client

# Install dependencies
npm install

# Start dev server
npm run dev
```

Frontend runs on **http://localhost:5173**

## Pre-loaded Data

On first startup, the backend seeds accounts (all use password `Memphis2026!`):

- Jasmine Worles — Director
- April Steele — Manager
- Jessica McMorric — Manager (`jessica.mcmorric@memphistn.gov`)
- Prathmesh Kulkarni — Team Member
- Justin Data — Team Member
- Forwadly — Team Member

**Sample Project**: Home 901 Website Revamp (In Progress, 65%)

## Role Permissions

| Action | Director | Manager | Team Member | Viewer |
|--------|----------|---------|-------------|--------|
| View projects | ✅ | ✅ | ✅ (assigned) | ✅ (assigned) |
| Create projects | ✅ | ✅ | ❌ | ❌ |
| Delete projects | ✅ | ❌ | ❌ | ❌ |
| Manage team | ✅ | ✅ | ❌ | ❌ |
| View reports | ✅ | ✅ | ❌ | ❌ |
| View audit log | ✅ | ❌ | ❌ | ❌ |

## Project Structure

```
cityhall_track/
├── api/
│   └── index.py            # Vercel Python Function entrypoint
├── app.py                  # Flask app + seed data
├── models.py                # SQLAlchemy models
├── auth.py                  # JWT utils + role decorators
├── routes/
│   ├── auth_routes.py
│   ├── project_routes.py
│   ├── task_routes.py
│   ├── team_routes.py
│   ├── document_routes.py
│   ├── report_routes.py
│   └── notification_routes.py
├── client/
│   ├── src/
│   │   ├── api/            # Axios API clients
│   │   ├── components/     # Reusable UI components
│   │   ├── context/        # Auth + Theme context
│   │   └── pages/          # Route pages
│   ├── package.json
│   └── tailwind.config.js
├── requirements.txt         # Python deps (shared by local dev + Vercel)
├── vercel.json
├── .env                      # local only, gitignored
└── README.md
```

## Environment Variables

`.env` (root, gitignored):
```
SECRET_KEY=your-flask-secret
JWT_SECRET_KEY=your-jwt-secret
DATABASE_URL=postgresql://...   # required in production / on Vercel
```

Vercel's deployment filesystem is read-only (only `/tmp` is writable, and it
doesn't persist between invocations), so SQLite doesn't work there. Set
`DATABASE_URL` in the Vercel project settings to a real Postgres instance
(Vercel Postgres, Neon, Supabase, etc.) before deploying, or every request
will fail trying to open the database file.

## Production Build

```bash
# Build frontend
cd client && npm run build

# The Flask app serves the built frontend from /
python app.py
```
