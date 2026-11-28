# Prakriti ka Yodha: gamified environmental education

A platform that teaches students about the environment through missions, challenges, games and a community, with eco-scores, levels, streaks and badges. Schools join as institutions with their own admins, teachers and classrooms.

## Features

### For students
- **Missions and impact tasks**: waste segregation, recyclable / biodegradable / non-recyclable sorting, community cleanups, planting a first tree, with **photo verification**
- **Eco-score, levels and streaks**: from *Eco-Sprout* → *Eco-Watcher* → *Eco-Advocate* → …, with badges awarded at each level (`config/level.config.ts`)
- **Learning hub** with AI-generated content
- **Mini-game** (`client_game/`) that records played games
- **Community** forum

### For teachers and institutions
- Institution admins invite teachers. Teachers create **classrooms** and **challenges**.
- Review student **submissions**
- Institution and platform **admin dashboards**

### AI content pipeline (`contentGeneration/`)
1. Scrape an environmental article (Playwright)
2. If scraping fails, fall back to the SciQ dataset
3. Embed and ingest into ChromaDB
4. Generate learning content with Gemini through LangChain (FastAPI service)

## Tech stack

| Layer | Tech |
|---|---|
| Backend | Node.js, Express 5, TypeScript, Prisma, PostgreSQL |
| Auth | Access and refresh tokens (JWT), bcrypt, 4 roles: Student / Teacher / Institution Admin / Admin |
| AI | LangChain, Gemini, ChromaDB, sentence-transformers, FastAPI |
| Frontend | React 19, Vite, TypeScript, Tailwind CSS v4, Framer Motion |

## Getting started

```bash
npm install
npx prisma migrate dev
npx tsc && node dist/server.js        # API

cd client && npm install && npm run dev
cd client_game && npm install && npm run dev

# optional: AI content pipeline
cd contentGeneration && pip install -r requirements.txt && python run_pipeline.py
```

`.env`:

```env
DATABASE_URL=postgresql://...
DIRECT_URL=postgresql://...
ACCESS_TOKEN_SECRET=...
REFRESH_TOKEN_SECRET=...
GOOGLE_API_KEY=your_gemini_key
FRONTEND_URL=http://localhost:5173
ADMIN_EMAIL=...
ADMIN_PASSWORD=...
PORT=5000
```
