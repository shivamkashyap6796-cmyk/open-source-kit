# Open-Source Dev Kit

A clean, 100% free & open-source starter environment ready for web apps, APIs, UI components, and automation.

## Structure

- `web/` — Node.js / React / Tailwind / Lucide / Motion / Hono / Supabase JS packages
- `api/` — Python venv (`.venv`) with FastAPI, Uvicorn, Playwright, Supabase client, HTTPX
- `AGENTS.md` — Coding rules & conventions for consistent, production-grade output

## Quick Commands

### Web (`web/`)
```bash
cd /home/antigravity/open-source-kit/web
npm run dev
```

### API (`api/`)
```bash
source /home/antigravity/open-source-kit/.venv/bin/activate
uvicorn main:app --reload
```

### Optional Heavy Services (run when needed)
- **n8n (workflow automation):** `npx n8n`
- **Playwright Chromium browser:** `source .venv/bin/activate && playwright install chromium`
- **Astro site scaffold:** `npm create astro@latest`
- **shadcn/ui init inside a React/Next project:** `npx shadcn@latest init`
