# Intent: <idea name>

<!-- Copy your idea's section from docs/ideas.md into the headings below. Keep it in business language: what and why, not how. -->

## Problem

<!-- Who struggles with what today, and what it costs. From "Today". -->

## Proposed outcome

<!-- The finished service, from "The service" and "AI does". What the user sees and does. -->

### The human checkpoint

<!-- From "Person signs off": who approves what, and why it can't be automatic. Nothing changes money, status or what a customer sees until they approve. -->

### Sample data

<!-- From "Sample data". All synthetic: no real people, customers, records or documents. -->

## Affected users and systems

<!-- The people who use it, and any systems it reads from or writes to (simulated in the MVP). -->

## Constraints

- The technology in `docs/TECH_STACK.md`, including the LLM adapter with its offline stub.
- It runs locally with one documented command and works with no LLM key (`LLM_MODE=stub`).
- Every approval is recorded with who, when and the reason.
- Every change is kept across a refresh and a restart. `npm run seed` resets to the sample data.

## Not in this change

<!-- From "Later", and anything else out of scope: sign-in, real integrations, real money movement. -->

## Success criteria

<!-- From "First MVP". Each one something a person can check in the browser. -->

1. Someone starts it with `npm run dev`, opens it in Chrome and sees sample data on every screen.
2. ...
3. With the stub and with a live key, every AI output is shown with the facts it used, and nothing happens until a person approves it.
4. Before it's called done, someone has used it end to end in a real browser, with no errors in the console. Passing tests is necessary but not enough.

## Open questions

<!-- What's for later. -->
