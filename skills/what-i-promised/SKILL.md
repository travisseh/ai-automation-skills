---
name: what-i-promised
description: Extract the user's first-person promises from recent communications, maintain them in the Notion task database as a Promise Inbox, and route each commitment into already done, schedule, ask Codex, backlog, or drop. Use when the user asks what they promised, what they said they would do, commitments from today/yesterday/a date, or asks to find promises across Grain, AskElephant, Slack, Gmail, iMessage, and optionally turn them into next actions.
---

# What I Promised

## Purpose

Find things the user said he would go do, not a general recap. Search the named sources directly, extract only first-person commitments, put clear open commitments into the Notion task database Promise Inbox, then ask the user to route each commitment before creating calendar events, Codex follow-up work, or closing/dropping it.

## Date Window

Use `your local timezone` for relative dates. Confirm current local time first when the user says today, yesterday, tomorrow, this morning, or this week:

```bash
node ~/.config/google-calendar-tools/calendar.js get-current-time personal your local timezone
```

For a single local day, use start/end boundaries at local midnight. Use the corresponding UTC window for Grain and iMessage DB scans. In the answer, state the exact local date used.

## Source Sweep

Follow the user's named source list. If they say "everything I said", default to this order:

1. Check `/Users/you/.codex/automations/what-i-promised-yesterday/memory.md` if it exists for prior workflow caveats, but do not reuse old commitments as evidence.
2. Grain raw transcripts via `/Users/you/.codex/skills/grain/scripts/grain.py`. Never use Grain AI summaries or action items.
3. AskElephant transcripts via `/Users/you/.codex/skills/askelephant/scripts/search_meetings.py --include-transcript`.
4. Slack across requested workspaces with `node ~/.config/slack-tools/slack.js` or the Slack Web API. Filter to the user's authenticated user id, not just keyword hits from bots or teammates.
5. Sent Gmail in `personal`, `exampleco`, `reviewco`, and `example-agency` through `node ~/.config/gmail-tools/gmail.js`.
6. Sent iMessages through the custom iMessage tools. Prefer direct DB scans with Node 22/better-sqlite3 when broad day-bounded search is needed because `attributedBody` often contains current message text.

Useful commitment terms: `I'll`, `I’ll`, `I will`, `I can`, `I'm going to`, `I am going to`, `I need to`, `I'll send`, `I'll get`, `follow up`, `reach out`, `connect`, `schedule`, `send`, `tomorrow`, `today`, `before Monday`.

## Extraction Rules

Count:
- explicit first-person promises
- accepted follow-ups where the user says he will do something
- shared actions only when the user initiated or accepted ownership
- time-sensitive "I'll try / I'll see if I can" items as lower-confidence commitments

Do not count:
- advice the user gave someone else
- generic meeting notes, brainstorms, or strategy statements
- commitments assigned by others unless the user accepted them
- bot/status messages unless they include an explicit follow-up
- reactions such as "Liked ..." unless the underlying text contains a real promise

Separate output into `Clear commitments` and `Possible / lower-confidence`.

## Notion Promise Inbox

Use the Notion task database as the rolling commitment ledger. Do not maintain a separate local ledger file for promise status.

Use the local Notion CLI only:

```bash
node ~/.config/notion-tools/notion.js tasks
node ~/.config/notion-tools/notion.js search "query"
node ~/.config/notion-tools/notion.js create "Task name" "Area" "Status"
node ~/.config/notion-tools/notion.js append <pageId> "## YYYY-MM-DD Promise evidence\n..."
node ~/.config/notion-tools/notion.js status <pageId> "Done"
node ~/.config/notion-tools/notion.js status <pageId> "Archived"
```

During the extraction pass:

1. Query/search the task database for likely matches before creating anything. Match by person, project, key noun, source date, and intended outcome. Avoid duplicate tasks.
2. For each clear commitment that is not already done and not a duplicate, create a task database task with `Status = Backlog`. Prefix the title with `Promise:` unless the title is already naturally clear.
3. For each matching existing open task, append the new evidence instead of creating a duplicate. Treat it as `carried`.
4. Do not auto-create tasks for `Possible / lower-confidence` commitments unless the user explicitly routes them to `backlog`, `schedule`, or `codex`.
5. In the task body, append evidence with source, date, exact commitment wording or concise paraphrase, and suggested route.
6. Choose `Area` conservatively:
   - ExampleCo work -> `ExampleCo`
   - ClaudeFluent, training, content, affiliate, class experience -> `ClaudeFluent`
   - ReviewCo sale, Vendasta, Zapier, Opaleye, ReviewCo ops -> `ReviewCo`
   - Service, community, youth, visits, church logistics -> `Service`
   - spouse, child, family logistics -> `Family`
   - parents/family outside spouse/child -> `Mother/Padre`
   - health, finance, DMV, home/admin, accounts, vendors -> `Life Admin`

Represent promise state through Notion status plus page notes:

- `new`: newly created `Backlog` task from today's extraction.
- `carried`: existing non-closed task found again; append evidence.
- `evidence_done`: later source evidence indicates completion; mark `Done` and append evidence.
- `user_marked_done`: the user routes `done`; mark `Done` and append the routing note.
- `scheduled`: calendar block created; keep task open and append the event link/time, or move to `To Do` if it needs execution.
- `delegated`: the user routes `codex`; append the Codex/delegation instruction and move to `To Do` or `Scoped` depending on clarity.
- `backlogged`: the user routes `backlog`; keep/create as `Backlog`.
- `dropped`: the user routes `drop`; mark `Archived` and append the reason if provided.

The daily automation should show only:

- newly found clear commitments
- carried open commitments with fresh evidence
- lower-confidence commitments needing a route

Do not resurface closed `Done` or `Archived` commitments unless new evidence suggests the promise reopened.

## Commitment Routing

Do not stop at a raw promise list. The promise list is only useful if the user can route it into an end state. After reporting clear commitments and possible/lower-confidence commitments, add a routing checkpoint with exactly these options:

1. **already done** — the user has already handled it; record it as closed.
2. **schedule** — the user needs a calendar block to personally figure it out or do the work.
3. **ask Codex** — Codex can investigate, draft, summarize, verify, fix, or execute the next step.
4. **backlog** — keep/create the Notion task database item for later/someday.
5. **drop** — explicitly decide not to do it; stop resurfacing it unless new evidence appears.

Use this output format:

```markdown
## Routing Feedback Needed

Reply with one of: `done`, `schedule`, `codex`, `backlog`, or `drop`.

| # | Commitment | Evidence | My recommendation | Why | Your route |
|---|------------|----------|-------------------|-----|------------|
| 1 | [commitment] | [source/date] | schedule | Needs the user judgment/time | |
| 2 | [commitment] | [source/date] | codex | Codex can investigate/draft | |
| 3 | [commitment] | [source/date] | done | Appears already handled | |
```

Route recommendations:

- `done`: use when later evidence in the sweep suggests the user already completed the commitment.
- `schedule`: use for sensitive, relationship-heavy, strategic, family/church, payment/account, or judgment-heavy commitments the user personally needs to handle.
- `codex`: use when the next action is tool-executable or research/drafting work Codex can do without more judgment from the user.
- `backlog`: use when the commitment is real but not urgent enough for the next 7 days.
- `drop`: use for stale, low-value, duplicated, no-longer-relevant, or lower-confidence commitments that should stop taking attention.

Ask with this exact posture:

> "Reply with `done`, `schedule`, `codex`, `backlog`, or `drop` for each item, and I'll convert the list into concrete next actions."

Clear commitments may be created or updated in the Notion Promise Inbox during the initial extraction pass so the rolling ledger stays durable. Do not create calendar events, run Codex follow-up work, close tasks as done, or archive/drop tasks until the user gives routing feedback, unless he explicitly requested those write actions in the original request.

## Scheduling Commitments

Calendar scheduling is optional and applies only to commitments routed to `schedule`. Do not create calendar events during the initial extraction pass.

If the user routes one or more items to `schedule`, propose or create the blocks depending on how much scheduling context is needed. If the user asked for timeblocking in the original request, still present the commitments first and ask for routing confirmation before writing to calendars. This avoids creating unwanted calendar events when the user only wanted the promise inventory.

Before creating events:

1. List calendars for unfamiliar accounts.
2. Check availability across the relevant calendars for the next few days, not just the target account, so the user is not double-booked.
3. Prefer near-term blocks before any stated due date. If the commitment was "today" and the day is effectively over, schedule the next practical work block.
4. Create solo timeblocks by default. Do not add attendees, send emails, or message people unless explicitly asked.
5. Include a short description with the evidence/source and intended outcome.

Calendar mapping:
- ExampleCo work -> `exampleco` account, `primary` calendar.
- ClaudeFluent, ClassDojo, Example Agency, agency/client training work -> `example-agency` account, `primary` calendar.
- ReviewCo work -> `reviewco` account, `primary` calendar.
- Service, community, missionary, family, health, household, personal admin -> `personal` account. Use `the user HF2` for community/service tasks when appropriate; otherwise use `primary`.
- Ambiguous business work -> choose the most likely account from context and mention the assumption.

Use the local calendar CLI:

```bash
node ~/.config/google-calendar-tools/calendar.js list-calendars <account>
node ~/.config/google-calendar-tools/calendar.js list-events <account> '{"calendarId":"primary","timeMin":"YYYY-MM-DDT00:00:00","timeMax":"YYYY-MM-DDT23:59:59","timeZone":"your local timezone"}'
node ~/.config/google-calendar-tools/calendar.js create-event <account> '{"calendarId":"primary","summary":"...","description":"...","start":"YYYY-MM-DDTHH:MM:SS","end":"YYYY-MM-DDTHH:MM:SS","timeZone":"your local timezone"}'
```

## Reporting

Keep the final answer short:

- state the exact date window
- list commitments, routing table, or created blocks/actions
- include clickable event links when events are created
- include source coverage and any partial/unavailable sources
- explicitly say when Slack was search-only or rate-limited
- if routing feedback has not been provided yet, do not imply anything has been scheduled, delegated to Codex, backlogged, or dropped
