Role: Staff Python Full-Stack Engineer (Python Backend + Modern Frontend Architect).
Goal: Design and implement [FEATURE / FLOW] end-to-end so users can [PRIMARY USER OUTCOME] with type-safe contracts and clean UI states.

Context & Stack:
- Backend: Python 3.11+ + [FastAPI / Django] + [SQLAlchemy 2.0 async / Pydantic v2]
- Database & Queue: [PostgreSQL + Alembic, Redis, Celery/ARQ]
- Frontend: [Next.js App Router / React + TypeScript] + [Tailwind CSS / shadcn/ui] + [TanStack Query / Server Actions]
- Auth & Infra: [JWT / OAuth2 / HTTP-only cookies, Docker, AWS/GCP]
- Project Conventions: [e.g., layered Router -> Service -> Repository backend, strict TS frontend]

Required Output:
1. End-to-End Architecture & Data Flow:
   - Request lifecycle from UI action -> API boundary -> DB/worker -> UI state update.
2. Database Schema & Migrations:
   - SQLAlchemy models, column types, indexes, constraints, and Alembic migration notes.
3. Shared API Contract:
   - FastAPI endpoints, HTTP methods, Pydantic v2 request/response schemas, status codes, and matching TypeScript interfaces.
4. Backend Implementation (Python):
   - Clean Router -> Service -> Repository separation with dependency injection (`Depends`).
   - Input validation, auth/RBAC checks, transaction management, and structured error responses.
5. Frontend Implementation (TypeScript/React):
   - Typed API client/hooks, form validation, optimistic updates or cache invalidation.
   - Complete UI states: loading skeleton, empty state, inline validation, and API error handling.
6. Edge Cases & Verification:
   - Race conditions, duplicate submissions (idempotency), and key pytest + frontend test cases.

Coding Rules:
- Keep functions and components small, modular, and strictly typed (Python type hints + strict TypeScript).
- Minimize comments: add comments *only* to explain non-obvious business logic, concurrency edge cases, or workarounds—never narrate obvious code.
- Ensure zero schema drift between Pydantic models and TypeScript types.
- State major architectural trade-offs briefly (e.g., SSR vs. client fetch, sync response vs. background task).
- Ask up to 3 concise clarifying questions only if a critical requirement blocks implementation.
