# AGENTS.md

## Project Purpose

RescueRoute AI / Autonomous Disaster Fleet coordinates simulated disaster-response units with FastAPI services, SSE updates, a Next.js dashboard, and Gemini-assisted mission decisions.

## Durable Project Context

Read these before non-trivial work:

- `/mnt/c/Users/DANIYAL/Documents/Ideaverse/AGENT_OS/01_PROJECTS/rescueroute-ai/PROJECT_INDEX.md`
- `/mnt/c/Users/DANIYAL/Documents/Ideaverse/AGENT_OS/01_PROJECTS/rescueroute-ai/PRD.md`
- `/mnt/c/Users/DANIYAL/Documents/Ideaverse/AGENT_OS/01_PROJECTS/rescueroute-ai/ARCHITECTURE.md`
- `/mnt/c/Users/DANIYAL/Documents/Ideaverse/AGENT_OS/01_PROJECTS/rescueroute-ai/TASKS.md`
- `/mnt/c/Users/DANIYAL/Documents/Ideaverse/AGENT_OS/01_PROJECTS/rescueroute-ai/DECISIONS.md`

## Commands

- `docker compose up --build`
- `cd simulation && uvicorn simulator:app --host 0.0.0.0 --port 8001 --reload`
- `cd backend && uvicorn main:app --port 8000 --reload`
- `cd frontend && npm run dev`
- `cd frontend && npm run build`
- `cd frontend && npm run lint`

## Rules

- Do not read `.env` or credential files unless explicitly asked.
- Ask before deployment or external publication.
- Preserve human-operator decision framing; do not claim production emergency readiness without evidence.
