# From six stages to a factory

`docs/six-stages.md` takes one change from idea to merge, with a person at every checkpoint. This guide covers the four steps after that. Each one moves more of the work to agents while keeping the person's sign-off:

1. **The harness:** checks and hooks that stop an agent shipping a failure or a secret.
2. **Subagents:** a reviewer and a UI checker, so every change gets the same review.
3. **Parallel work:** two changes built at once, in separate worktrees.
4. **The factory:** a GitHub issue becomes a reviewed pull request, with no one typing code.

Do them in order, on a project that has been through the six stages at least once. Each step depends on the one before it.

## 1. The harness

Work on a branch `harness`.

1. Write `docs/STANDARDS.md` by hand from `docs/templates/STANDARDS.md`. Then:
   ```
   Point to docs/STANDARDS.md from AGENTS.md, and add a line to docs/REVIEW.md to check changes against it. Don't change docs/STANDARDS.md.
   ```
2. Add the checks:
   ```
   Add npm run check and npm run check:quick: Prettier, ESLint, ruff format and check, tsc, a complexity limit and gitleaks, then the tests. Fix what they find in the code, without turning off or loosening any rule.
   ```
3. Add the hooks, then restart Claude Code:
   ```
   Add a lefthook pre-commit hook that runs the quick checks on staged files, a Claude Code hook that runs npm run check:quick when you finish a turn and sends failures back to you, and a hook that blocks reading or editing any file called .env.
   ```
4. **Make it fail.** Commit a fake API key and check that the pre-commit hook stops it. Then ask the agent to read `.env` and check that the hook refuses.
5. Merge `harness` into `main`.

## 2. Subagents

1. Create them, then restart Claude Code so they load:
   ```
   Create two project subagents in .claude/agents/. reviewer: reviews the changes on a branch against docs/REVIEW.md and reports findings by severity; it only reads files and runs commands that read, and never changes anything; it runs on a different model from this session. ui-check: opens the running app with the Playwright MCP server, takes a screenshot of each page, checks it against the brand skill and docs/spec.md, and reports anything off-brand or broken; it saves screenshots in .playwright-mcp/, which git ignores, and runs on Sonnet.
   ```
2. With the app running: "Use the ui-check subagent on every page." Then, in a fresh session: "Use the reviewer subagent to review this branch against main."
3. Fix the Important findings, run `npm run check`, and merge through a pull request that another engineer approves.

From here on, Stage 5's review is done by the reviewer subagent.

## 3. Two changes in parallel, in worktrees

Pick two small follow-ups from the idea's "Later" line.

1. **Find the shared work first.** One engineer acts as **lead**. Write both intents in `docs/changes/<feature>/intent.md`, then:
   ```
   Read both intents in docs/changes/. List what both would build or change in shared code.
   ```
   The lead makes those shared changes once, on a branch `prepare`, and merges it into `main`.
2. **Build in parallel.** Each engineer works in their own worktree:
   ```
   git worktree add ../<repo>-<feature> -b <feature> main
   cd ../<repo>-<feature> && npm install
   ```
   Run Plan, Design (spec only) and Build in one session, then `npm run check:quick`, push, and open a pull request.
3. **Merge (lead).** "Use the reviewer subagent on each pull request." Merge one, then have the agent merge `main` into the other and resolve any conflicts. Run `npm run check` on `main`.

**Watch out:**

- Two Alembic migrations from the same parent make two heads, so the lead fixes the chain and checks `npm run seed`.
- A new worktree has no `node_modules`, so its commits fail the hook until `npm install`.
- Two `npm run check` runs on one machine clash on test ports. Take turns.
- A branch can be checked out in only one worktree at a time.

## 4. The factory

An issue labelled `factory` starts a GitHub Actions workflow that installs Claude Code and runs the six stages' prompts from `.github/factory/`. It opens a pull request with its intent, plan, ui-check report and review in `docs/changes/<change>/`. A separate review workflow comments on pull requests that people open.

To set it up:

1. Add `.github/workflows/factory.yml`, `merging-agent.yml`, `review.yml` and the stage prompts in `.github/factory/`.
2. Add a `CLAUDE_CODE_OAUTH_TOKEN` repository secret (from `claude setup-token`).
3. Allow Actions to create pull requests, and create a `factory` label.
4. File one small, low-risk issue from the idea's "Later" line, and review the pull request it produces as a team.

**Watch out:** a factory run uses a lot of the plan it runs on, so start with small issues. The token goes only into the GitHub secret, never into a chat or a file.

**Where people still sign off:** the factory drafts the change, but a person approves every pull request before it merges, and no AI output changes money, status or anything a customer sees without a recorded human approval. Decide as a team which kinds of issue the factory may take, and set the review depth by risk (`docs/ideas.md`, "Risk").
