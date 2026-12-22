# The six stages: a guide for each team

Anthropic's AI-native SDLC, adapted for our ideas. Every stage ends with a file in the repo and a commit, so any person or fresh agent session can pick up from the repo alone.

| Stage | The person's checkpoint | File it leaves | Commit message |
|---|---|---|---|
| 1. Plan | The intent is agreed | `docs/intent.md` | `Plan: intent.md agreed` |
| 2. Design | The spec and the look are approved | `docs/spec.md`, `docs/mockups/` | `Design: spec.md`, `Design: chosen mockup` |
| 3. Build | The plan has been questioned, then built | `docs/plan.md`, the code | `Build: plan.md`, `Build: the MVP` |
| 4. Test | Every check passes, and a person has used it | tests, screenshots | `Test: check command` |
| 5. Deploy | The review's Important findings are fixed, then merged | `docs/REVIEW.md`, the review | `Deploy: review fixes` |
| 6. Maintain | What was learned is written down | `docs/STATUS.md`, `docs/IMPROVE.md` | `Maintain: status` |

**Rules for every stage:**

- Work on a branch, such as `mvp`, never on `main`.
- Leave the commits to the person. The agent doesn't commit.
- Read the agent's changes before committing, and fix what's wrong.
- Start a fresh session (`/clear`) before the build and before a review, so the context is clean.
- Whoever owns the brand reviews every Design output and the Test stage's screenshots.

## Stage 1: Plan

Copy your idea from `docs/ideas.md` into `docs/intent.md`, using `docs/templates/intent.md`. Then:

```
Read docs/intent.md and interview me about anything unclear or missing: scope, users, the human sign-off points, constraints and what success looks like. Then update intent.md with my answers.
```

Answer as the product owner. Check that the intent names **who signs off what**, and that the sample data is synthetic.

## Stage 2: Design

### The spec

```
Read docs/intent.md and write docs/spec.md with the requirements and the design for the MVP. Follow docs/TECH_STACK.md and the brand skill. List any constraints and concerns at the top. Include a section on the LLM adapter and its offline stub, the approvals and audit trail, security, and testing with Playwright.
```

Answer each concern and have the agent update the spec. Check it against the intent's success criteria.

### Choose the look

```
Make one mockup of the MVP's main screen as an HTML file in docs/mockups/, following docs/spec.md and the brand skill. Take a screenshot of it with Playwright and save it beside the HTML.
```

With more time, ask for three different mockups and choose one. The agent records the choice and the reasons in `docs/spec.md`.

## Stage 3: Build

### Write the plan

```
Read docs/intent.md and docs/spec.md and write docs/plan.md with four sections: Files that change, Order of work, Risks and Proof. Order the work in phases. Proof lists the unit and end-to-end tests, and the LLM stub's fixed responses they rely on. Don't write any code yet.
```

Question the plan: What could this break? Which step is riskiest? What did you decide against? Where could the AI output be wrong, and what does the person see to catch it? Revise until another engineer could build from `docs/plan.md` alone.

### Build

Start a fresh session (`/clear`), then:

```
Implement docs/plan.md, following its order of work. Write the tests in its Proof section and run them as you go. Use the LLM stub in every test. Leave the commits to me.
```

## Stage 4: Test

```
Make sure npm test runs all the unit and end-to-end tests and fails if any fail. Add it to AGENTS.md, run it, fix failures until it passes, and show me the output.
```

```
Start the app, use Playwright to compare it with the chosen mockup, and fix what differs. Show me the screenshots.
```

Then **use it yourself**, in Chrome, with the stub and once with a real LLM key if you have one. Check every success criterion in `docs/intent.md`. Try to make the AI give a wrong answer and check that the person would catch it.

## Stage 5: Deploy

Write `docs/REVIEW.md` from `docs/templates/REVIEW.md` **by hand**: it's your team's policy, not the agent's. Then, in a fresh session:

```
Review the changes on this branch against main, following docs/REVIEW.md. List the findings by severity. Don't change anything.
```

Fix every Important finding, run `npm test` again, and merge the branch into `main`. Once you have a reviewer subagent (`docs/factory.md`), it does the review.

## Stage 6: Maintain

Use the app as its user would for ten minutes. Add what you'd change next, and anything that surprised you, to `docs/STATUS.md`. Once the harness exists, run `docs/IMPROVE.md`: a mistake that happened twice becomes a rule or a check.

## Next: the factory

Once a project has been through all six stages, `docs/factory.md` adds the harness, subagents, parallel work and the factory.
