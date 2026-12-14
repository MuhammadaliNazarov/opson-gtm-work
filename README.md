# Opson GTM: what I built

At [Opson](https://opson.ai) (formerly Expedite) I built most of the outbound engine in the company's go-to-market platform: the system that finds leads, writes to them on email and LinkedIn, and keeps that safe to run at scale.

The code is Opson's and stays private. This page lists what I shipped there.

**Nov 2026 · 35 merged PRs · 6 more in review**

**Stack:** TypeScript, React, TanStack Router/Query, oRPC, Zod, Drizzle on Postgres, Express, a Chrome extension, an MCP server for AI agents, pnpm + Turborepo.

## What I built

### 1. Multi-channel outbound sequences
A sequence engine that runs email and LinkedIn steps per person, with waits and conditions.
- Runs stop when the person replies, on email or LinkedIn; inbound Gmail replies are matched to their threads.
- Production hardening: leased runs that recover when a worker dies, bounce handling, one-click unsubscribe (RFC 8058), send windows, no double contact across campaigns, a kill switch.
- Split the sender into small, tested modules (600-line cap per service file).

### 2. Deliverability and do-not-contact
- Daily caps per mailbox, ramp-up and auto-pause per sending domain.
- Sends spread over a pool of mailboxes; first emails are verified before sending.
- A shared do-not-contact list, applied on every channel.
- Merge fields are checked before a sequence can start.

### 3. LinkedIn automation
- A Chrome extension that runs LinkedIn tasks (visits, invites, messages) and reports accepted invites and replies.
- A task queue with server-side limits, and an auto-pause when invites stop being accepted.

### 4. Human review of AI-written emails
- Agent-written emails wait for a person's approval.
- A review mode for each campaign: check the first N emails, flagged ones, or a sample.

### 5. Lead signals and scoring
- Typed signal ingest with fit and urgency scores, and conversion reports by signal type.
- Outreach can quote a signal only after it's checked against its source page.
- A daily news-watch lead feed.
- Contact finding for people who are missing an email or can only be reached on LinkedIn.

### 6. Inbound and accelerator batches
- Enquiries are sorted into held replies, won deals are handed off, and expansion triggers become follow-up drafts.
- Accelerator programmes, a batch calendar, founder import and routing.

### 7. Tools for AI agents (MCP)
- Agents can preview, start, pause and follow campaigns, run outbound with sampled review, and ghostwrite posts in the house voice.

### 8. Evals and reporting
- An outcome scoreboard and eval harness for agent drafts, plus CI tests.
- Campaign reports that lead with replies: reply rate, share of interested replies, sends per meeting.
- In review: a LinkedIn-first vs email-first experiment, split by company, with a report for each arm.

## All merged PRs

| Date | PR |
|---|---|
| 2026-11-24 | #258 feat(mcp): ghostwrite_post prompt for Opson posts in house voice |
| 2026-11-24 | #257 chore(gtm): remove four files nothing imports |
| 2026-11-24 | #256 feat: Prospeo contact finder, fire-next-step tool, visit cap test, people at each step |
| 2026-11-24 | #255 feat(campaign-report): replies first: reply rate, interested share, sends per meeting |
| 2026-11-24 | #253 fix(linkedin): live profile/connections shapes, own-profile guard, report accepts/replies, easier setup |
| 2026-11-20 | #248 feat(gtm): personal Manage views, and Signals moves to Platform (rebased copy of #184) |
| 2026-11-20 | #246 feat(linkedin-connect): the extension runs LinkedIn tasks and reports replies and accepted invites |
| 2026-11-20 | #245 feat(sequences): LinkedIn replies stop runs, invite-accepted condition, low-acceptance pause |
| 2026-11-20 | #244 feat(outreach): find missing contacts, LinkedIn-only people, and a per-campaign outreach report |
| 2026-11-20 | #243 fix(alerts): post outreach alerts only to their own Slack webhook |
| 2026-11-20 | #242 feat(sequences): run LinkedIn steps through a server-limited task queue |
| 2026-11-20 | #241 feat(sequences): verify first emails, send from a mailbox pool, spread sends evenly |
| 2026-11-20 | #240 feat(sequences): leave out people we must not contact, on every channel |
| 2026-11-20 | #239 feat(sequences): cap, ramp and auto-pause cold email per sending domain |
| 2026-11-20 | #238 feat(mcp): agents run outbound campaigns with sampled review, LinkedIn checks and a default sequence |
| 2026-11-20 | #237 feat: daily news watch lead feed (off by default) |
| 2026-11-20 | #235 fix(services): block sequence starts that use unknown merge fields |
| 2026-11-20 | #234 fix(review): hold every email saves without a sample percent |
| 2026-11-20 | #233 feat(gtm): show signal scores, and suggest the computed tier on lead signals |
| 2026-11-19 | #231 fix(sequences): give back the send slot when a check throws; fence recordSent to the walk lease |
| 2026-11-19 | #230 refactor(sequences): split the campaign sender into small files, cap service files at 600 lines |
| 2026-11-18 | #227 fix(gmail): restore #192's reviewed version of inbound reply recording |
| 2026-11-19 | #209 fix(sequences): production hardening for outbound sequences (leases, bounces, opt-out, revoked Gmail, send window, duplicates, kill switch) |
| 2026-11-18 | #208 feat(inbound): triage enquiries into held replies, log financing on hold, hand off won deals, and turn expansion triggers into held follow-ups |
| 2026-11-18 | #207 feat(signals): typed signal ingest, fit and urgency score, a pathway-read queue and conversion by signal type |
| 2026-11-18 | #206 feat(batches): accelerator programmes, batch calendar, founder import and routing |
| 2026-11-18 | #205 feat(review): per-campaign flagged + sample review mode, off by default |
| 2026-11-18 | #203 feat(signals): signals outreach can quote, checked on their source page |
| 2026-11-18 | #197 feat(sequences): cap daily sends per mailbox |
| 2026-11-18 | #195 feat(evals): outcome scoreboard, eval harness, draft feedback pairs and CI tests |
| 2026-11-18 | #194 feat(sequences): hold agent-written emails for a person's approval |
| 2026-11-18 | #193 feat(sequences): stop a run when the person replies |
| 2026-11-18 | #192 feat(sequences): record inbound Gmail replies on sequence threads |
| 2026-11-18 | #191 fix(services): keep a cancelled sequence run cancelled |
| 2026-11-18 | #190 feat(mcp): let agents preview, start, pause and follow campaign sequences |

PR numbers refer to the private Opson repository.
