# Idea catalogue: AI-native services

Ten product ideas that fit most businesses. Each is written so a team can take it through Anthropic's six stages (`docs/six-stages.md`) and build a first version in a few hours, then keep growing it. Teams can also bring their own idea, as long as it follows the pattern below.

Every idea follows the same pattern, from the "AI-native service companies" idea (`docs/yc-context.md`):

> **Sell the finished service, not a tool.** AI does the work between checkpoints. A named person signs off where accountability matters: money moving, a customer told something, a decision recorded, something published.

## How to read each idea

| Field | Meaning |
|---|---|
| **The service** | The outcome someone would pay for, in one line |
| **Today** | Who does this now, by hand |
| **AI does** | The work the product's LLM calls do |
| **Person signs off** | The checkpoint that stays human, and why |
| **First MVP** | What a team of two builds in about 60 minutes of agent time |
| **Later** | Where it goes after the first MVP |
| **Sample data** | What the seed must contain to make every screen look alive |
| **Risk** | Low, medium or high: how much a mistake costs, and how much review it needs |
| **Fit** | How well it suits a first project: ★ to ★★★ |

All sample data is **synthetic**. No real people, customers, records or documents go into any repo, prompt or screenshot.

## At a glance

| # | Idea | Area | Risk | Fit | Start here |
|---|---|---|---|---|---|
| 1 | [Support inbox triage](#1-support-inbox-triage) | Support | Low | ★★★ | Yes |
| 2 | [Two-source reconciliation](#2-two-source-reconciliation) | Operations, finance | Medium | ★★★ | Yes |
| 3 | [Document checklist review](#3-document-checklist-review) | Operations, legal | Medium | ★★★ | Yes |
| 4 | [Expense claim checker](#4-expense-claim-checker) | Finance | Low | ★★★ | |
| 5 | [Incident write-up drafter](#5-incident-write-up-drafter) | Engineering | Low | ★★ | |
| 6 | [Knowledge base gap finder](#6-knowledge-base-gap-finder) | Support, content | Low | ★★ | |
| 7 | [Purchase request intake](#7-purchase-request-intake) | Procurement | Medium | ★★ | |
| 8 | [Daily operations briefing](#8-daily-operations-briefing) | Management | Medium | ★★ | |
| 9 | [Lead qualification and first email](#9-lead-qualification-and-first-email) | Sales | Low | ★★ | |
| 10 | [Candidate screening notes](#10-candidate-screening-notes) | Hiring | High | ★ | |

The recommended three are low to medium risk, have clear sample data and a visible human checkpoint, and need no outside system to look real. The high-risk idea suits a later change, once the harness, review policy and evals are in place.

---

## 1. Support inbox triage

- **The service:** every incoming request sorted, prioritised and answered, with a reply ready to send.
- **Today:** a support agent reads each message, tags it, decides how urgent it is, and writes a reply from scratch or from saved snippets.
- **AI does:** classifies each request (topic, urgency, sentiment), pulls the relevant help articles, and drafts a reply that cites them.
- **Person signs off:** a support agent approves, edits or rejects every reply before it is sent. Nothing reaches a customer without approval.
- **First MVP:**
  - An inbox of sample requests, sorted by the AI's urgency, with the reason shown.
  - A draft reply beside each request, with the articles it used.
  - Approve, edit or reject, with the reason kept.
- **Later:** learn from edits, route to the right team, track response times.
- **Sample data:** 30 requests across 5 topics, with a few angry, a few urgent and a few ambiguous; 10 short help articles.
- **Risk:** low.
- **Fit:** ★★★

## 2. Two-source reconciliation

- **The service:** two lists that should agree are matched every day, with every gap explained and a fix ready to approve.
- **Today:** an analyst matches two spreadsheets by hand (orders against invoices, stock counts against the system, bookings against payments) and chases the differences by email.
- **AI does:** matches records, including near-matches (a typo in a reference, a split line, a rounding difference). For each gap it writes a plain explanation and proposes a fix: link two records, adjust one, or ask someone a question.
- **Person signs off:** an analyst approves each proposed fix. Records change only after approval.
- **First MVP:**
  - Load sample records from two sources.
  - Auto-match the exact matches, and show the near-matches and gaps in a queue, with the AI's explanation and proposed fix.
  - Approve or reject each fix, with the reason kept.
  - A summary: match rate, open gaps by age.
- **Later:** rules learned from approved fixes, a period-end sign-off.
- **Sample data:** 200 records per source, about 85% exact matches, the rest near-matches and true gaps of a few kinds.
- **Risk:** medium.
- **Fit:** ★★★

## 3. Document checklist review

- **The service:** every incoming document checked against a checklist, with what's missing or unusual flagged and explained.
- **Today:** a reviewer reads contracts, supplier forms or applications line by line against a checklist.
- **AI does:** extracts the key fields, checks each checklist item, quotes the passage it relied on, and flags anything missing or out of the ordinary.
- **Person signs off:** a reviewer accepts or overrides each finding and signs off the document as approved, returned or escalated.
- **First MVP:**
  - A queue of sample documents with their status.
  - For each, the checklist with pass, fail or unsure per item, and the quoted passage beside it.
  - Override any item, then approve, return or escalate the document, with the reason kept.
- **Later:** several checklists by document type, a letter drafted for returned documents.
- **Sample data:** 15 short synthetic documents as text, a 10-item checklist, some documents complete and some with planted problems.
- **Risk:** medium.
- **Fit:** ★★★

## 4. Expense claim checker

- **The service:** every expense claim checked against policy, with a recommendation ready for the approver.
- **Today:** a manager or finance team checks receipts, amounts and categories against the policy by eye.
- **AI does:** reads each claim line, checks it against the written policy, and recommends approve, query or reject, quoting the policy rule.
- **Person signs off:** the approver decides every claim. Nothing is paid without approval.
- **First MVP:**
  - A list of sample claims with the AI's recommendation and the rule it applied.
  - Approve, query or reject each one, with the reason kept.
  - A view of the policy rules most often broken.
- **Later:** duplicate detection, spending trends by team.
- **Sample data:** 40 claims from 8 made-up people, a one-page policy, a few claims over limit or in the wrong category.
- **Risk:** low.
- **Fit:** ★★★

## 5. Incident write-up drafter

- **The service:** every incident gets a clear write-up within a day, ready for the team to review.
- **Today:** an engineer pieces together the timeline from chat, alerts and logs, then writes it up.
- **AI does:** builds a timeline from the sample events, and drafts the summary, impact, likely cause and follow-up actions.
- **Person signs off:** the incident lead edits and approves the write-up before it's shared. Follow-up actions are assigned by a person.
- **First MVP:**
  - A list of sample incidents.
  - For each, the generated timeline and the draft write-up, with the events each statement came from.
  - Edit and approve, with the approver recorded.
- **Later:** link similar past incidents, track follow-up actions.
- **Sample data:** 5 incidents, each with 20–40 timestamped events from alerts, chat and deploys.
- **Risk:** low.
- **Fit:** ★★

## 6. Knowledge base gap finder

- **The service:** the help centre stays complete, with new articles proposed from what customers actually ask.
- **Today:** a content editor reads requests now and then and guesses what's missing.
- **AI does:** groups recent requests by theme, finds themes with no matching article, and drafts a new article for each.
- **Person signs off:** an editor approves, edits or rejects each draft before it's published.
- **First MVP:**
  - Themes with request counts, and whether an article exists.
  - A draft article for each gap, with the requests it came from.
  - Approve, edit or reject, with the reason kept.
- **Later:** flag out-of-date articles, measure whether a new article cut requests.
- **Sample data:** 100 requests across 10 themes, and 12 existing articles that cover only some of them.
- **Risk:** low.
- **Fit:** ★★

## 7. Purchase request intake

- **The service:** every purchase request checked, completed and routed to the right approver.
- **Today:** requests arrive by email or form, often incomplete, and someone chases details and works out who must approve.
- **AI does:** reads the request, fills in the category and supplier, flags missing details, checks the budget and proposes the approval route.
- **Person signs off:** the budget owner approves every request. The AI never approves or orders anything.
- **First MVP:**
  - A queue of sample requests with the AI's completed fields and flags.
  - The proposed approver and the rule behind it.
  - Approve or reject, with the reason kept, and the remaining budget updated.
- **Later:** supplier suggestions, spend reports.
- **Sample data:** 25 requests, 5 budgets with owners, a short approval policy by amount and category.
- **Risk:** medium.
- **Fit:** ★★

## 8. Daily operations briefing

- **The service:** a short, accurate briefing on yesterday's operations every morning.
- **Today:** a manager pulls numbers from several reports and writes a summary.
- **AI does:** reads the day's metrics and events, picks out what changed and why it matters, and drafts the briefing with the figures it used.
- **Person signs off:** the manager edits and approves the briefing before it goes out.
- **First MVP:**
  - A dashboard of sample metrics for a day.
  - The draft briefing, each statement linked to its figures.
  - Edit, approve and "send" (recorded, not sent).
- **Later:** compare against targets, a weekly version.
- **Sample data:** 30 days of synthetic metrics for 6 measures, and a list of notable events.
- **Risk:** medium: a wrong number misleads decisions.
- **Fit:** ★★

## 9. Lead qualification and first email

- **The service:** every new lead scored and given a tailored first email, ready to send.
- **Today:** a salesperson researches each lead and writes an email.
- **AI does:** scores each lead against the ideal-customer profile, explains the score, and drafts a first email.
- **Person signs off:** the salesperson approves or edits every email before it's sent.
- **First MVP:**
  - A list of sample leads with score and reason.
  - A draft email for each, with the facts it used.
  - Approve, edit or reject, with the reason kept.
- **Later:** follow-up sequences, learning from replies.
- **Sample data:** 40 made-up companies and contacts, and a one-paragraph ideal-customer profile.
- **Risk:** low.
- **Fit:** ★★

## 10. Candidate screening notes

- **The service:** every application summarised against the role's criteria, ready for the recruiter.
- **Today:** a recruiter reads each CV against the job description.
- **AI does:** summarises each application against the stated criteria only, quoting the evidence, without ranking people.
- **Person signs off:** the recruiter makes every decision. The AI never rejects or ranks a candidate.
- **First MVP:**
  - A list of sample applications for one role.
  - Notes per criterion, with quoted evidence.
  - The recruiter's decision and reason, recorded.
- **Later:** fairness checks across groups, interview question suggestions.
- **Sample data:** 20 synthetic CVs, and one job description with 6 criteria.
- **Risk:** high: hiring decisions are regulated in many places, and bias is a real harm.
- **Fit:** ★

---

## The parts every idea shares

These suit a shared foundation. Once more than one idea is under way, a lead builds them once and every project uses them. Building them before a workshop leaves teams more time for their own idea:

- **The LLM adapter** with an offline stub (`docs/TECH_STACK.md`).
- **An approvals queue:** an item, a proposed action, the AI's reasoning, approve or reject with a reason, and who and when.
- **An audit log** of every approval and every change that matters.
- **A seed script** that resets the database to synthetic sample data.

## Choosing an idea

1. Each team of two or three picks one idea. If several teams start at once, take different ideas so you can compare approaches.
2. Prefer ★★★ ideas for a first project. Keep the high-risk ideas for once the harness and review policy exist (`docs/factory.md`).
3. Bringing your own? Check it has real work someone does by hand today, a clear job for the AI, a named person who signs off, and sample data you can make up safely.
4. Copy the idea's section into `docs/intent.md` using `docs/templates/intent.md`, then start Stage 1.

## Adding an idea

Copy any section above, fill in every field, and add a row to "At a glance". An idea without a clear "Person signs off" isn't ready.
