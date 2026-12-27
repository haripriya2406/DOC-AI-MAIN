# AI Academic Assistant

Mobile-first AI academic productivity application built with **React Native + Expo (TypeScript)**, **FastAPI (Python)**, **Supabase (PostgreSQL + Auth + Storage + pgvector)**, and **Google Gemini**.

> See [APP_LOGIC.md](./APP_LOGIC.md) for product requirements, [AI_BUILD_INSTRUCTIONS.md](./AI_BUILD_INSTRUCTIONS.md) for engineering standards, and [implementation.md](./implementation.md) for phase-by-phase progress.

---

## Project Structure

```text
academic-assistant/
├── mobile/                  # Expo + React Native + TypeScript app
│   ├── app/                 # Expo Router routes ((auth), (tabs), feature screens)
│   ├── src/
│   │   ├── components/      # Reusable glassmorphic UI components
│   │   ├── features/        # Feature-specific modules
│   │   ├── hooks/           # Custom hooks
│   │   ├── services/        # Authenticated FastAPI client & service wrappers
│   │   ├── store/           # Zustand state stores
│   │   ├── types/           # Shared TypeScript interfaces
│   │   ├── constants/       # App constants & config
│   │   ├── utils/           # Helpers & validators
│   │   ├── theme/           # Light & Dark Glassmorphism design tokens
│   │   └── lib/             # Supabase client & secure storage adapter
│   └── assets/              # App icons, splash, auth glass backdrop
├── backend/                 # Python + FastAPI API server
│   ├── app/
│   │   ├── api/             # Routes & auth dependencies (/api/v1)
│   │   ├── core/            # Security (JWT verification), exceptions, logging
│   │   ├── services/        # Gemini, document, OCR, RAG, quiz, citation, integrity, export
│   │   ├── schemas/         # Pydantic request/response contracts
│   │   ├── repositories/    # Supabase data access layer
│   │   ├── prompts/         # Structured AI prompt templates
│   │   └── utils/           # Validation & sanitization helpers
│   └── tests/               # Pytest suite
├── database/
│   ├── migrations/          # Version-controlled PostgreSQL / Supabase migrations
│   └── seed/                # Optional dev seed scripts (never fake prod output)
└── docs/                    # Architecture & operational documentation
```

---

## UI Theme – Glassmorphism (Light & Dark)

Inspired by `129-Glass Login Form/` (dark frosted glass over atmospheric backdrop) and the soft icy-blue glass/neumorphic light reference:
- **Dark mode:** Translucent frosted glass panels (`BlurView`), crisp luminous borders (`rgba(255,255,255,0.28)`–`0.5`), deep dusk backdrop, high-contrast white typography, glowing white/blue actions.
- **Light mode:** Cool icy slate canvas (`#EAF0F7`) with soft floating glass orbs, frosted translucent white cards, subtle blue-slate elevation shadows, deep navy typography (`#0F172A`), royal blue accents (`#2563EB`), and recessed pill inputs with icons.

---

## Local Setup

### 1. Database (Supabase)
1. Create a Supabase project.
2. Enable the `pgvector` extension (included in `001_initial_schema.sql`).
3. Apply `database/migrations/001_initial_schema.sql` in the Supabase SQL Editor (or via Supabase CLI).
4. Verify a **private** storage bucket named `documents` exists and RLS is enabled on all tables.

### 2. Backend (FastAPI)
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Fill in SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, SUPABASE_JWT_SECRET, GEMINI_API_KEY
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
Health check: `http://localhost:8000/api/v1/health` (and `/health`).

### 3. Mobile (Expo)
Requires **Node.js (LTS)** installed and on `PATH`.
```powershell
cd mobile
npm install
Copy-Item .env.example .env
# Fill in EXPO_PUBLIC_SUPABASE_URL, EXPO_PUBLIC_SUPABASE_ANON_KEY, EXPO_PUBLIC_API_BASE_URL
npx expo start
```

> **Security rule:** Never place `GEMINI_API_KEY` or `SUPABASE_SERVICE_ROLE_KEY` in `mobile/`. Only the publishable/anon Supabase key is allowed in client code with RLS enforced.
"# DOC-AI-MAIN" 
