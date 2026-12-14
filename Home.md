# Agent Task Runner — Wiki

**Agent Task Runner** is a small practice project: give an AI agent a task like "summarise these URLs" and watch every step live in the browser — with token usage and estimated cost per task.

## ✅ What's been done

**Backend (Python · FastAPI)**

- Hand-written Claude tool-use loop: Claude asks for `fetch_url`, the backend runs it and sends the result back, until `end_turn` (max 6 steps; a 7th raises).
- Tool failures (`is_error=True`), `refusal` and `max_tokens` truncation are handled explicitly; server-side fallback on refusal.
- Live progress over WebSocket (`/ws`): new task `{"prompt": "..."}` or reconnect `{"task_id": "...", "last_seq": 3}`.
- Refresh-safe tasks: runs live in the background; every event carries a `seq`, is kept in memory and saved to Supabase (`task_events`), so a reconnecting page only receives the missed events (deduplicated by `seq`).
- Supabase Postgres (`tasks`, `task_events`) with Row Level Security enabled — a public key reads 0 rows and writes are rejected.
- Pydantic models for requests/responses (`StartTask`, `ResumeTask`, `TaskOut`) and emitted events (`AgentEvent`).
- `fetch_url` hardening: SSRF guard (loopback/private/link-local blocked, also after redirects), 2 MB response cap, content-type allowlist, `script/style/noscript` stripped, whitespace collapsed, 2,500-char budget.
- Every key lives in one git-ignored `.env` at the repo root, read through `backend/app/config.py`.

**Frontend (Next.js 16 · TypeScript · Tailwind)**

- Client-rendered live page (steps, tokens, estimated cost, final result) plus a server-rendered `/history` page.
- `useTaskSocket` hook: reconnect with `last_seq`, dedupe, task id in `localStorage`, retry policy (5 × 2 s), resume after refresh.
- WCAG 2.2 AA basics: labelled input, keyboard-complete, visible focus ring, `role="status"` announcements, ≥ 24 px targets; axe-core tests in CI.

**Quality & automation**

- 36 pytest tests (fake Claude client — no API calls, no cost) and 13 Vitest tests (including 3 axe accessibility checks).
- ruff, mypy, prettier, `tsc --noEmit`, eslint, `next build` and `npm audit` run in GitHub Actions.
- CI runs only on pushes to `main` (i.e. when a feature branch is merged) and needs no secrets; the manual `claude-smoke.yml` workflow can use the `ANTHROPIC_API_KEY` repository secret.
- `main` is protected by a ruleset (no deletion, no force push except repository admins, PR required).
- Dependabot (pip / npm / GitHub Actions), CodeQL default setup, secret scanning + push protection, pre-commit hooks, `.editorconfig`, MIT license.

## ✨ Highlights

- **Refresh never loses progress** — sequence-numbered events + `last_seq` catch-up, replayed from memory or from Supabase after a server restart.
- **Cost-aware agent** — low effort, `max_tokens` 1500, 2,500-char pages, script/style stripped, one fetch per URL, 6-step cap, per-step token usage and USD cost on screen.
- **Zero-cost CI** — the fake Claude client keeps tests deterministic and free; CI needs no secrets at all.
- **Safety by default** — SSRF guard, RLS, pydantic validation, a single env file, least-privilege workflow tokens.
- **Accessible** — axe checks in CI plus manual keyboard passes, visible focus everywhere.

## 🔭 Future improvements

- Deploy (ECS / App Runner / Fly.io); multiple instances would need a shared channel (Redis pub/sub or Postgres `LISTEN/NOTIFY`) and a real task queue so restarts don't drop running tasks.
- Auth: Supabase Auth with per-user RLS policies (`user_id = auth.uid()`).
- Rate limiting and a per-task token budget before exposing it publicly.
- Stream the final answer token-by-token; more token savings (prompt caching once the system prompt grows).
- End-to-end Playwright tests, coverage reporting, and a fuller WCAG audit with screen-reader users.
- TypeScript 7 once `typescript-eslint` supports it (tracked in PR #9).
