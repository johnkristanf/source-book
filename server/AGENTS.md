# AGENTS.md — server/

Backend rules. Applies to everything under `server/`. Inherits the root
`AGENTS.md` (secrets, git, scope, verification); where this file is more
specific, this file wins.

## Stack (do not change without being asked)

- **FastAPI** (app factory in `app/main.py`) + **Uvicorn**, **Pydantic v2**
  (`pydantic-settings` for config), **SQLAlchemy 2.0** (async), **Alembic**
  migrations, **passlib/bcrypt + python-jose (JWT)** for auth primitives.
- Python ≥ 3.10. Package manager: **uv only** — `uv sync`, `uv add`,
  `uv add --dev`, `uv run`. Never `pip`, hand-made venvs, or
  `requirements.txt`. Lockfile `uv.lock` is generated — never hand-edit.
- Dev extras (pytest, httpx) live in the `dev` dependency-group in
  `pyproject.toml`; run them with `uv run --group dev …`.

## Commands (run from `server/`)

```bash
uv sync                                            # install/update env (.venv)
uv run uvicorn app.main:app --reload               # dev server → http://127.0.0.1:8000
uv run python app/main.py                           # equivalent entry point
uv run --group dev pytest                          # tests
uv run alembic revision -m "<msg>"                 # new migration (see Migrations)
uv run alembic upgrade head                        # apply migrations
uv run alembic current                             # show current DB revision
```

Interactive API docs: `/docs`, OpenAPI JSON: `/api/v1/openapi.json`,
health: `GET /health`. There is no lint/type script configured yet — don't
invent one or claim it passed; import/compile checks are the gate (below).

## Architecture — Layered, Keep It That Way

Layer rules (enforced in review):

1. **Endpoints are thin.** No SQL, no hashing, no business rules inline —
   validate via schema, delegate to a service, return a schema.
2. **Services own business logic** and all DB access. Services receive the
   session (via `dependencies.py`); they never create engines or read env.
3. **Models know persistence only** — no validation-for-display, no HTTP types.
4. **Schemas are the API contract.** Every endpoint declares
   `response_model=`; never return ORM objects or raw dicts from endpoints
   (the `/health` dict in `main.py` is the sole exception). Separate
   create/update/read schemas; never accept a full model as input.
   Fields marked write-only (password) must not appear in read schemas.
5. **Core is leaf-level.** `core/` must not import from `api/`, `models/`,
   `schemas/`, or `services/`. If something needs cross-layer access it
   doesn't belong in `core/`.
6. New router wiring goes in `api/v1/router.py` (mounted once in `main.py`
   with `settings.API_V1_STR`); never `include_router` from an endpoint file.
7. Versioned surface is `/api/v1` only. Breaking changes → new version or an
   explicit user decision — never silently break a published v1 contract
   (client depends on it; see root §5).

## Configuration & Secrets

- All settings come from `app.core.config.Settings` (env-backed, `.env` file).
  Add a new setting there **and** a placeholder to `.env.example` in the same
  change. Never read `os.getenv` outside `config.py`, never hardcode URLs,
  ports, secrets, or credentials anywhere (code, tests, migrations, docs).
- **Never touch `.env`** (root §3): don't read/print/edit/commit it; in
  tests use fixtures/overrides, never the developer's real `.env` values.
- Defaults in `Settings` must be safe placeholders
  (`SECRET_KEY` defaults to a "change-me" sentinel, not a real secret) so
  importing the app never requires real secrets, but production must fail
  loudly on the sentinel — if you add such a setting, guard it.

## Database & Migrations

- Async SQLAlchemy 2.0 style everywhere (`Mapped`, `mapped_column`,
  `select()`); sessions only via `dependencies.py`. No sync engine, no raw
  string SQL, no string-formatted queries — parameterized/select constructs only.
- Every model change ships with an Alembic migration in the same change:
  `uv run alembic revision --autogenerate -m "<imperative msg>"`, then
  **review the generated file** before applying. `alembic/env.py` must get
  its URL/`target_metadata` from `settings`/models — wire it up if it is
  still a stub before autogenerating; never hardcode a DB URL in `env.py`
  or `alembic.ini` beyond the existing placeholder.
- **Never edit an already-applied migration.** Fix forward with a new one.
  Never delete migration files. Downgrade path must work (`alembic
  downgrade -1` after your change) unless the change is irreversible by
  design — then say so explicitly.
- Migrations contain no secrets/data dumps; data migrations use ORM/DML
  via the connection, reviewed line by line. Test against a throwaway DB,
  never the developer's real database.

## Security Rules

- Passwords: hash with `core/security.py` (passlib/bcrypt) — never store,
  log, return, or compare plaintext. Tokens: JWT via `core/security.py`
  with `settings.SECRET_KEY`/`ALGORITHM`; verify signature + expiry on every
  protected route through `dependencies.py`, server-side, every time.
- Authentication ≠ authorization: endpoints that touch a resource check
  ownership/permission in the service layer; never trust a client-supplied
  user id, role, or "is_admin" flag.
- Validate with Pydantic schemas at the edge (lengths, ranges, enums);
  set sensible `max_length`/constraints on schema fields. Return proper
  status codes (201 on create, 404/409/422 semantically) — don't leak stack
  traces, SQL, or internal paths in error responses.
- CORS: explicit allow-list from settings only, never `allow_origins=["*"]`
  combined with credentials. New origins are a settings change + user ask.

## Testing

- Tests live in `tests/` mirroring the app (`tests/api/v1/test_<resource>.py`);
  fixtures only in `tests/conftest.py` (test app/client, isolated test DB).
- Test through the HTTP layer (`httpx`/`TestClient` against `app.main:app`)
  with the dependency-overridden test session — never the real DB, never
  network, never the developer's `.env`.
- Cover the happy path **and** the rejection paths your change introduces
  (401/403/404/422). A schema/permission change without a negative test is
  incomplete.
- `uv run --group dev pytest` must pass. If a failure pre-dates your change,
  prove it (e.g. `git stash` → rerun) and report it as pre-existing.

## Style

- Pydantic v2 idioms (`model_config`, `Field`, `computed_field`); type every
  function signature. `from __future__ import annotations` not needed on 3.10+.
- `async def` endpoints/services consistently (the app is async; don't block
  the loop with sync calls — run sync libs via the existing patterns only).
- Snake_case modules/functions, PascalCase classes; one resource per
  model/schema/service/endpoint file matching the existing layout.
- Logging via `logging`/FastAPI defaults; never `print()` secrets or payloads.
- **All imports at module level.** Never import inside a function, method,
  or block — function-local imports hide dependencies, defeat static
  analysis/linters, and add per-call overhead. The sole exception is breaking
  a genuine circular import that cannot be resolved by restructuring (moving
  the shared code to `core/`, a shared schema/type module, or
  `TYPE_CHECKING` guards). When you must use one, add a one-line comment
  naming the cycle it breaks (e.g. `# local import: breaks cycle with
  app.services.user_service`) and flag the underlying cycle for a proper
  fix. Convenience, avoiding a slow import, or "only used here" are not
  valid reasons.

## Verification (required before calling server work done)

```bash
uv sync
uv run python -c "from app.main import app"                       # imports clean
uv run --group dev pytest                                          # tests pass
uv run alembic upgrade head && uv run alembic current             # if migration changed
```

Plus, for endpoint changes: start
`uv run uvicorn app.main:app --reload`, `curl` the changed route(s) and
`/health`, confirm `/docs` renders the new schema. Report actual output —
never claim a green run you didn't execute. Clean up any `__pycache__`/
test DB files your verification created.
