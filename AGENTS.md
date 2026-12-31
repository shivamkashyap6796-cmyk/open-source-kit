# Project Coding Rules (Open-Source First)

## General Principles
- Prefer **free, open-source (MIT / Apache 2.0)** libraries and self-hostable tools.
- Keep code modular, typed where helpful, readable, and minimal—no unnecessary bloat.
- Never hardcode secrets or API keys; always use `.env` files and `.env.example`.

## Frontend & UI
- Use **Tailwind CSS** for styling, **Lucide** for icons, and **Motion** for subtle, purposeful animations.
- Build accessible, responsive layouts (mobile-first) with clean spacing, contrast, and semantic HTML.
- Use **shadcn/ui**-style composable components (`clsx` + `tailwind-merge` helper).

## Backend & Data
- Python APIs: **FastAPI** with Pydantic models, clear status codes, and async handlers where I/O-bound.
- JS/TS APIs: **Hono** for lightweight, fast edge/Node endpoints.
- Auth/DB: **Supabase** (Postgres + Auth + Storage) or local SQLite for fast prototypes.

## Testing & Automation
- Use **Playwright** for E2E browser checks and web automation.
- Verify builds/imports and run smoke checks before claiming work is done.
