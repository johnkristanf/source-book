# AGENTS.md — Source Book (Monorepo Root)

Instructions for AI coding agents working in this repository. Read this file
first, then the nearest `AGENTS.md` in the directory you are editing.

## 1. Hierarchy & Precedence

This repo uses a **hierarchical AGENTS.md** layout:

| File | Scope |
| --- | --- |
| `AGENTS.md` (this file) | Whole monorepo: cross-cutting rules, boundaries, workflow |
| `client/AGENTS.md` | Everything under `client/` — React Router frontend (overrides this file where more specific) |
| `server/AGENTS.md` | Everything under `server/` — FastAPI backend (overrides this file where more specific) |

Rules:

1. The **nearest** `AGENTS.md` to the file being edited wins on conflicts.
2. **Non-overridable everywhere**, even if a nested file appears to allow it:
   secrets handling (§3), no destructive git operations (§4), no scope creep (§2).
3. If instructions conflict across levels, or with the user's request, **stop
   and ask** — do not silently pick one.
4. Keep changes to these files minimal and only when commands, structure, or
   conventions actually change. Do not rewrite them unprompted.

## 2. Scope & Change Discipline

- Make the **smallest change** that satisfies the request. Do not refactor,
  rename, or "improve" unrelated code in the same task.
- A question gets an answer, not an edit. Edit only when asked for a change.
- Preserve the user's in-progress work: run `git status` before editing and
  never overwrite, discard, or revert unfamiliar changes. Ask if unsure
  whether a change is yours or the user's.
- Follow existing patterns, naming, and structure in the touched area over
  generic preferences. Consistency beats cleverness.
- Do **not** add files, tests, docs, CLI entry points, config, or dependencies
  the user did not ask for. Suggest them as follow-ups instead.
- No new dependency without justification. Prefer what is already installed.
  When adding one: use the package manager's CLI (never hand-edit lockfiles),
  and explain why in one line.
- Don't invent commands, scripts, routes, env vars, or file paths. Verify
  against the repo (`package.json`, `pyproject.toml`, actual files) first.

## 3. Secrets & Environment — Hard Rules

- **Never read, print, edit, copy, commit, or log `.env`** (in `server/`,
  `client/`, or anywhere). If a task seems to require it, work from
  `.env.example` and ask the user to apply secret changes themselves.
- Only `.env.example` files may be edited/committed. Add new variables there
  (key + placeholder value, never a real secret) **and** to the settings class
  that consumes them. Never invent a secret value.
- Never commit real credentials, tokens, keys, or connection strings — in
  code, tests, fixtures, docs, commit messages, or chat output. Redact them
  if encountered; flag a leak to the user instead of repeating it.
- `.env*` is gitignored. If you ever find a secret tracked by git, stop and
  tell the user; do not "fix" it by committing a redacted version.
- Client-exposed env vars must be prefixed `VITE_` and must never contain
  secrets — anything in the client bundle is public. Secrets live on the
  server only.
- All secret/config access goes through the typed settings object
  (`server/app/core/config.py`). No scattered `os.getenv` / `import.meta.env`
  reads, no hardcoded URLs, keys, or secrets in code.

## 4. Git Rules

- **Never commit, push, create branches/PRs, or change git history unless the
  user explicitly asks.** Default is working-tree edits only.
- Never run destructive commands (`reset --hard`, `checkout -- <path>`,
  `clean -fd`, force-push, amend) without explicit instruction.
- Stage specific files only (`git add <path>`); never `git add -A` / `git add .`
  (avoids sweeping in `.env`, build output, or user WIP).
- When committing (only when asked): Conventional Commits, intent-only message,
  one logical change per commit. Verify `git diff --cached` contains no
  secrets or generated artifacts before committing.

## 5. Monorepo Boundaries

- `client/` and `server/` are independent apps. **No cross-imports**, no
  shared source directories, no reaching into the other app's files.
- The **only** contract between them is the HTTP API under `/api/v1`
  (OpenAPI at `/api/v1/openapi.json`). If you change a request/response shape:
  update the server schema, the client types/call site, and tests for both —
  in the same change. Prefer additive, backward-compatible changes; flag
  breaking changes to the user before making them.
- No business logic in the client beyond presentation; no rendering concerns
  in the server. Authorization is always enforced server-side — the client
  is never a trust boundary.
- Each app has its own lockfile and toolchain — never mix them:
  - Client: **npm only** (`package-lock.json` exists). Never introduce
    pnpm/yarn/bun lockfiles or switch managers without being asked.
  - Server: **uv only** (`uv sync`, `uv add`, `uv run`). Never `pip`,
    `venv` by hand, or a hand-written `requirements.txt`.
- Run commands from the app's own directory (`client/` or `server/`), not the
  repo root, unless a root tool is explicitly introduced.

## 6. Generated Files — Do Not Edit

Never hand-edit, and never commit unless they are the intended output:

- `client/node_modules/`, `client/build/`, `client/.react-router/`
- `server/.venv/`, `**/__pycache__/`, `*.egg-info/`, `*.db`/`*.sqlite*`
- Lockfiles by hand: `client/package-lock.json`, `server/uv.lock`
  (regenerate only via `npm install` / `uv sync` / `uv add|remove`).
- Alembic migration files **once applied** anywhere — write a new migration
  instead of editing history (see `server/AGENTS.md`).

## 7. Verification — Prove It, Don't Claim It

Verify with execution whenever the change is runnable. Minimum per app:

|                         | Client (`client/`)        | Server (`server/`)            |
| ----------------------- | ------------------------- | ----------------------------- |
| Install                 | `npm install`             | `uv sync`                     |
| Dev server              | `npm run dev` (:5173)     | `uv run uvicorn app.main:app --reload` (:8000) |
| Type check / compile    | `npm run typecheck`       | `uv run python -m compileall app` / import `app.main` |
| Test                    | `npm test` *(if added)*   | `uv run --group dev pytest`   |
| Production build        | `npm run build`           | *(n/a — run the app)*         |

- If a script/test doesn't exist yet, say so — don't fabricate a passing run.
- For API changes, smoke-test the running server (`curl /health`, `/docs`)
  and report the actual status/output.
- Run the **narrowest relevant** check first; broaden only if the change
  touches shared/core code. Acknowledge pre-existing failures as such —
  distinguish them from failures your change introduced.
- Report results honestly: what ran, what passed, what was not run and why.

## 8. Code Quality Baseline

- TypeScript strict / Python fully typed at boundaries. No `any` escapes,
  no `type: ignore` / `# noqa` without a comment explaining why.
- Validate all external input (forms, API payloads, URL params) at the edge;
  never trust client-submitted data, ids, or roles.
- Parameterized queries only — never string-format SQL. Hash passwords with
  the security utilities, never store or log plaintext secrets/PII.
- Accessible UI by default: semantic HTML, keyboard operable, visible focus,
  labels/ARIA where needed, sufficient contrast in light **and** dark mode.
- No emojis as icons (use Lucide via shadcn) and no decorative linear
  gradients (especially purple/blue) as a substitute for real design.
- Comments explain *why*, briefly. No long-winded commented-out code — delete it.

## 9. Task Workflow

1. Read this file + the nested `AGENTS.md` for the target app + any skill
   files already present (e.g. `client/.agents/skills/`).
2. Inspect the actual code/config you will touch. `git status` first.
3. Make the minimal, targeted edit. Reuse existing components/utilities.
4. Verify per §7. Fix failures your change caused; report pre-existing ones.
5. Summarize in ≤ ~10 lines: what changed, where, how it was verified, and
   any assumption made. Lead with the outcome.

When a request is ambiguous, destructive, or crosses the client/server
contract, ask one focused question instead of guessing.
