# Agent Instructions — AskViraBot (ViraBot)

## Environment & Dependencies
- Python 3.11–3.13 (`pyproject.toml`, `requirements.txt`, `requirements-dev.txt`), `python-telegram-bot`, Supabase/PostgreSQL, optional Redis, Flask (`web/`), Render (`render.yaml`, `Dockerfile`).
- Install: `pip install -r requirements.txt -r requirements-dev.txt`

## Commands
| Task | Command |
|------|---------|
| Run single test file | `pytest tests/<file>.py -q` |
| Run full test suite | `pytest -q` |
| Lint (Ruff) | `ruff check .` |
| Supabase keep-alive check | `python scripts/run_supabase_keep_alive.py` |

## External References
| Need | File |
|------|------|
| Setup & stack overview | `README.md` |
| Security policy | `SECURITY.md` |
| Public release guidelines | `docs/public-release.md` |
| Database schema | `database_schema.sql` |
| CI pipeline | `.github/workflows/ci.yml` |

## Key Conventions & Invariants
- Public repository under proprietary `LICENSE`: keep `.env.example` strictly placeholder-only and never commit Telegram, Supabase, Redis, or OpenRouter credentials.
- Pydantic settings validate required env vars at import time; offline tests require dummy `TELEGRAM_BOT_TOKEN`, `SUPABASE_URL`, and `SUPABASE_KEY` values (see `.github/workflows/ci.yml`).
- Run `ruff check .` and `pytest -q` before committing; CI runs on Python 3.11, 3.12, and 3.13.
- Preserve multilingual `locales/` / `languages.json` consistency and `supabase-keep-alive.yml` table contract (`users.user_id`).
