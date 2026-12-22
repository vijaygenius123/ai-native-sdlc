# AI-native SDLC

A template repo: each team builds one AI-native service, through six stages, then moves to a factory model.

## Where to find things

- `docs/intent.md`: what this team is building (written at Stage 1, from `docs/ideas.md`)
- `docs/spec.md`: the requirements and design (Stage 2)
- `docs/plan.md`: the build plan (Stage 3)
- `docs/six-stages.md`: how each stage works
- `docs/factory.md`: the harness, subagents, parallel work and the factory
- `docs/TECH_STACK.md`: the stack, including the LLM adapter and its offline stub
- `docs/ideas.md`: the idea catalogue
- `docs/REVIEW.md` and `docs/STANDARDS.md`: the review policy and coding standards, once the team writes them
- `docs/STATUS.md`: what's done so far, and how to run the app

## Rules

- Leave the commits to the person. Don't commit.
- Sample data is synthetic. Never add real people, customers, records or documents.
- No AI output changes money, status or anything a customer sees without a recorded human approval.
- Model calls go only through the LLM adapter, and tests use the stub.
- Never read or write the `.env` file, or put a secret in code, docs or a prompt.
- Stop every server and background command you start.
- Update `docs/STATUS.md` when you finish a piece of work.
