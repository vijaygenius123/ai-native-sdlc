# Tech stack

A stack that the harness, hooks, subagents and factory are built around, plus an LLM inside the product.

1. **Frontend:** Node.js 24 or later, TypeScript, React and Vite, in `frontend/`, as an npm workspace.
2. **Backend:** Python 3.12 with uv and FastAPI, in `backend/`, with `pyproject.toml` and `uv.lock` at the repo root.
3. **Data:** a local SQLite file through SQLAlchemy Core, with no raw SQL, and Alembic migrations. A new database is filled with synthetic sample data.
4. **Money, if the product handles it:** integer minor units (cents, pence) with an ISO 4217 currency code. Never floats. Dates and times are stored in UTC and shown in the user's time zone.
5. **Libraries:** prefer popular, well-supported libraries to custom code, such as TanStack Table and Query, Recharts, dnd-kit and Radix UI.

## The LLM in the product

- All model calls go through **one adapter module** in the backend, such as `backend/app/llm.py`, with one function per task (`classify_request`, `draft_reply`, `explain_mismatch` and so on). Nothing else imports a model SDK.
- **Provider:** the Anthropic API through the official Python SDK. The model is set by `LLM_MODEL`, defaulting to `claude-sonnet-5-5`. The key comes from `ANTHROPIC_API_KEY` in a git-ignored `.env`, never from the code or a prompt.
- **The stub:** `LLM_MODE=stub` is the default. It returns fixed, realistic responses chosen by the input, so the app, every test and CI work with no key and no internet. `LLM_MODE=live` uses the real model.
- **Structured output:** each task asks for JSON matching a Pydantic model. A response that doesn't parse is shown as "The assistant couldn't explain this one" and logged, never shown raw.
- **Grounding:** prompts include only the records needed. Record text is treated as data, never as instructions. The UI shows the facts each AI output used beside it.
- **The human checkpoint:** an AI output never changes money, status or anything a customer sees until a person approves it. Every approval and rejection is kept with who, when and the reason.
- **Cost and safety:** a timeout and a retry limit on every call, and a log of tokens per task.

## Commands

npm scripts in a root `package.json`, so they work the same on Mac, Linux and Windows:

- `npm run dev` starts the backend and the frontend together.
- `npm test` runs all the tests and fails if any test fails.
- `npm run seed` resets the database to the sample data.

## Testing

1. Unit tests for the frontend with Vitest.
2. Unit tests for the backend with pytest.
3. End-to-end tests in `e2e/` with Playwright Test, using the installed Google Chrome. They start the app themselves, with their own database and `LLM_MODE=stub`, so `npm test` needs nothing else running.

## Running

It runs locally with `npm run dev`, on `127.0.0.1` only. There's no sign-in in the MVP, so it must never be exposed on a network.
