# AI-native SDLC: from six stages to a factory

A starting repo for learning the AI-native SDLC by building something useful, then moving to a factory model, where agents turn issues into reviewed pull requests.

Two ideas run through it:

1. **In the product:** sell the finished service, not a tool. AI does the work, and a named person signs off where accountability matters (`docs/yc-context.md`).
2. **In how we build:** the coding agent does the work, and engineers sign off at each stage's checkpoint: intent, spec, mockup, plan, checks and review. The factory takes that further, without removing the sign-offs.

The ideas are AI-native services that fit most businesses, and teams can bring their own. There's no app code yet: a team creates its own repo from this template and builds one idea from scratch.

## What's here

| File | What it's for |
|---|---|
| `docs/ideas.md` | Ten product ideas, each with the service, the AI's work, the human checkpoint, a first MVP and its sample data |
| `docs/yc-context.md` | The "AI-native service companies" idea behind them, with its caveats |
| `docs/six-stages.md` | Plan, Design, Build, Test, Deploy, Maintain: what each stage leaves, and the prompts |
| `docs/factory.md` | The next steps: the harness, subagents, parallel work in worktrees and the factory |
| `docs/TECH_STACK.md` | The stack, including the LLM adapter and its offline stub |
| `docs/templates/` | Starting points for the intent, the review policy, the coding standards and the brand |

## What you need

| Tool | Version | Check |
|---|---|---|
| Git | recent | `git --version` |
| Node.js | **24 or later** | `node -v` |
| uv (runs Python 3.12) | latest | `uv --version` |
| Google Chrome | latest | open it |
| gitleaks (secret scanner) | latest | `gitleaks version` |
| Claude Code | latest | `claude --version` |
| GitHub CLI (optional) | latest | `gh --version` |

## Starting a project

1. Create a repo from this template and clone it.
2. Pick an idea from `docs/ideas.md`.
3. Follow `docs/six-stages.md` from Stage 1.
4. Once the first version is merged, work through `docs/factory.md`.

## Running it as a 3-hour workshop

About 2 h 15 min of it is hands-on. Teams of 2–3, each with its own repo from this template, and the tools above installed beforehand.

| Time | Block | Mins |
|---|---|---|
| 0:00 | Kick-off: the pattern, the six stages, the rules | 20 |
| 0:20 | Choose and shape the idea: what the AI does, who signs off what | 15 |
| 0:35 | Stage 1: Plan, cut to 2–3 success criteria | 15 |
| 0:50 | Stage 2: Design, the spec and one mockup | 20 |
| 1:10 | Stage 3: Plan the build, and question it | 10 |
| 1:20 | Build, with the break inside it | 60 |
| 2:20 | Test and review, then merge | 15 |
| 2:35 | Show-and-tell | 15 |
| 2:50 | Next: the factory (`docs/factory.md`) | 10 |

The process is fixed: the stages, the checkpoints and the rules. What teams build is theirs: the idea, the split between the AI and the person, the look, and a stretch feature if they finish early. Building the shared parts (`docs/ideas.md`, "The parts every idea shares") before the day leaves more of the build hour for each team's own idea.

**Synthetic data only.** No real people, customers, records or documents go into the repo, the prompts or a chat. API keys and tokens go only into a git-ignored `.env` file or a GitHub secret.
