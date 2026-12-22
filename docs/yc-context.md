# Context: AI-native service companies

Why the ideas in `docs/ideas.md` are written the way they are.

## The source

- **Article:** "Why Y Combinator Is Betting on AI-Native Agencies (2026)", https://ai-native-agency.com/blog/yc-ai-native-agency, updated 10 June 2026.
- **Caveat:** the article is published by a company that sells AI agency services, and no author is named. Treat it as a readable summary with a point of view, not as research.
- **What it points to:** YC's Request for Startups, Summer 2026, at ycombinator.com/rfs, under "AI-Native Service Companies". Read YC's own page before quoting it in a presentation. The article attributes the thesis to YC Group Partner Aaron Epstein.

## The idea, as the article reports it

- YC wants "AI-native companies that don't sell software—they sell the service."
- The reason: "The total spend on services is many times larger than the spend on software."
- What YC is looking for: a company that "replaces a service—not just improves it."
- The article's framing is "services-as-software": deliver the finished outcome with a cost structure closer to software than to a services firm.

The article also gives margin and headcount figures, such as agencies at 20–35% net against AI-native firms at 65–80% gross, and a 10-person firm matching a 100-person one. **It gives no source for them.** Use them as illustrations, if at all.

The article's examples of where this applies are marketing, sales, legal (including regulatory compliance work), accounting and bookkeeping (categorisation and reconciliation, with CPA review), and recruiting. Applying the idea to our own work is our own step, not the article's.

## What we take from it

The four points below come from the article. How we apply them is ours.

1. **Sell the outcome.** Each idea is described by the finished service ("every request answered, with a reply ready to approve"), not the tool ("a ticket dashboard").
2. **People sign off at the checkpoints that carry accountability.** The article says regulation usually governs the quality of the output and who is accountable, not the tools, and that firms should keep human sign-off where it's required. Every idea has a "Person signs off" line, and the product records who approved what, and when.
3. **The advantage is the workflow, not the model.** The article credits proprietary workflows, domain knowledge, QA processes and prompting, not the base model. So our ideas put their effort into the queue, the checks, the evidence shown beside each AI output, and the audit trail.
4. **Every approval teaches the system.** The article's "data flywheel": each piece of work improves the next. In our ideas, approved and rejected AI proposals, with reasons, are kept as data for evals and better prompts later.

## The same idea, inside the team

This repo applies the idea twice:

- **In the product:** the app does a service, with AI between human checkpoints.
- **In how we build it:** the coding agent does the work between the engineers' checkpoints. Those are the agreed intent, the approved spec and mockup, the questioned plan, the passing checks, and the reviewed pull request. That is Anthropic's six-stage SDLC (`docs/six-stages.md`), and the factory (`docs/factory.md`) takes it further.
