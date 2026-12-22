# Review policy

<!-- Write this yourselves at Stage 5. It's your team's policy. -->

Every change is reviewed against this policy before it merges. The reviewer reports its findings and doesn't change any code.

## Passes

Make a separate pass over every change for each of these:

- **Bugs:** the code does what it's meant to, including when something goes wrong.
- **Security:** no secrets or personal data are exposed, and nobody can do what they shouldn't.
- **Data and numbers:** money is integer minor units with a currency code, dates keep their time zone, and rounding is explicit.
- **The human checkpoint:** no AI output changes money, status or anything a customer sees without a recorded approval.
- **LLM safety:** model calls go only through the adapter; record text is treated as data; unparseable output is handled; tests use the stub.
- **Matches spec.md and plan.md:** the change does what those documents say, with nothing missing and nothing extra.
- **Standards:** the change follows `docs/STANDARDS.md`.

## Important

An Important finding must be fixed before the change merges. A finding is Important if the change breaks behavior that should work, leaks data, lets an AI output act without approval, gets money or data wrong, or breaks a rule in AGENTS.md.

## Nits

A nit is a small point, such as style or naming, that doesn't block the merge. Report at most five per review.
