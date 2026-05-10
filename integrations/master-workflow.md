# Master workflow — Propozel ↔ Paperclip ↔ this company

End-to-end flow showing what each system + actor does, in order, for a
typical client engagement. Read this when designing any new agent
behaviour or when explaining the architecture to a stakeholder.

## Roles in the system

| Actor | Lives in | Responsibility |
|---|---|---|
| **Client / Chairman** | Email + propozel.com share-view URL | Reads briefings, asks questions in meetings, makes business decisions |
| **Consultant** | Propozel UI (`https://propozel.com`) | Owns the engagement, validates artifacts, publishes share views, presents |
| **Engagement Lead agent** | Paperclip UI (`https://nclerk.com`) + Propozel API | Orchestrates the agent team, gates artifacts before they reach consultant |
| **Specialist agents** (Discovery / Analyst / Strategist / Briefing) | Paperclip + Propozel API | Produce the actual content the consultant edits |
| **Propozel platform** | Cloudflare Pages + Supabase | System of record: stores all content_items, sources, share_views |
| **Paperclip / n-clerk** | Railway + Supabase (Postgres) | System of work: runs agents, holds engagement workspace per company |
| **Cloudflare AI Gateway** | Cloudflare edge | LLM proxy with logging + cost tracking |
| **Cloudflare R2** | Cloudflare object storage | Confidential engagement artifacts (transcripts, real names) |

## End-to-end flow — happy path

```
┌─ CLIENT SIGNS UP ──────────────────────────────────────────────────┐
│ 1. Consultant creates Propozel project for the client             │
│    POST /rest/v1/projects (via Propozel UI)                       │
│ 2. Consultant invites client board to chairman share view         │
│    Manual via Propozel UI                                         │
└────────────────────────────────────────────────────────────────────┘

┌─ ENGAGEMENT KICKS OFF ─────────────────────────────────────────────┐
│ 3. Consultant creates first sprint in Propozel                    │
│    POST /rest/v1/sprints (via Propozel UI), status=active        │
│ 4. Consultant tells Paperclip: "assign consult company to this    │
│    project". Done by:                                             │
│    - Open Paperclip → IPCom is a separate company; switch to      │
│      Digital Product Consulting workspace                         │
│    - Create new Issue tagged `engagement-kickoff`                 │
│      with the Propozel project URL in body                        │
│    - Assignee: Engagement Lead                                    │
│ 5. Engagement Lead wakes (heartbeat 30s):                         │
│    - GET /rest/v1/projects?slug=eq.<slug> — confirms project      │
│    - GET /rest/v1/sprints?...&status=eq.active — finds Sprint 1   │
│    - Reads sprint.focus + executive_summary                       │
│    - Posts initial plan as a Paperclip comment for human review   │
└────────────────────────────────────────────────────────────────────┘

┌─ SPRINT 1 — DISCOVERY KICKS OFF ───────────────────────────────────┐
│ 6. Engagement Lead decomposes Sprint 1 into sub-tasks:            │
│    - "Run desk research on industry X" → Discovery Scout          │
│    - "Draft interview guide for buyer persona Y" → Discovery Scout │
│    - "Identify 3 expert interviewees" → Discovery Scout           │
│    Each → Paperclip Issue, assigned, with Propozel sprint_id link │
│                                                                    │
│ 7. Discovery Scout wakes per task:                                │
│    - Runs WebFetch + WebSearch for desk research                  │
│    - Drafts interview guide using consulting-method §M5           │
│    - For each result: POST /rest/v1/sources (per                  │
│      propozel-integration §P3.3)                                  │
│    - Comments back on Paperclip Issue with Propozel link          │
│                                                                    │
│ 8. Consultant reviews sources in Propozel UI:                     │
│    - Edits where needed (real names removed, confidentiality set) │
│    - May trigger interviews (out-of-band, real people)            │
│    - Uploads transcripts as new Sources                           │
│                                                                    │
│ 9. Discovery Scout cleans up transcripts on next wake:            │
│    - Detects new sources via GET /rest/v1/sources                 │
│      (filter: created_after=last_run, captured_by=consultant)     │
│    - For each: clean transcript, extract observations             │
│    - POST cleaned transcript + observations as new Sources        │
└────────────────────────────────────────────────────────────────────┘

┌─ SPRINT 1 — ANALYSIS ─────────────────────────────────────────────┐
│ 10. Engagement Lead detects sources reach threshold (e.g. 8+      │
│     sources for sprint), files Issue: "synthesize Sprint 1        │
│     sources into findings" → Finding Analyst                      │
│                                                                    │
│ 11. Finding Analyst wakes:                                        │
│     - GET /rest/v1/sources?sprint_id=eq.<active>                  │
│     - Cluster by claim                                            │
│     - For each cluster: draft finding, score CU per               │
│       certainty-engine, derive hill position                      │
│     - POST /rest/v1/content_items as `validation_status:          │
│       unvalidated`, type: 'finding', cu_tier+cu_value set         │
│     - For high-impact + low-cu_value: file Issue for Decision     │
│       Strategist to stress-test                                   │
│     - Comment back on parent Issue with finding count + Propozel  │
│       filter URL                                                  │
└────────────────────────────────────────────────────────────────────┘

┌─ SPRINT 2–4 — VALIDATION + DECISIONS ─────────────────────────────┐
│ 12. Consultant reviews findings in Propozel UI:                   │
│     - Promotes ready findings: PATCH validation_status='validated' │
│       (Propozel UI does this; agents detect via webhook §W2)      │
│     - Demotes weak ones: PATCH 'needs_clarification'              │
│     - Adds missing sources                                        │
│                                                                    │
│ 13. Decision Strategist wakes when validated findings cluster:    │
│     - GET /rest/v1/content_items?type=eq.finding                  │
│       &validation_status=eq.validated                             │
│     - Cluster by category + check derivable decisions             │
│     - Run stress tests on cu_value < 0.5 + priority >= medium     │
│     - POST decisions + recommendations as `unvalidated`           │
│     - Update findings via PATCH if stress-test demoted them       │
│                                                                    │
│ 14. Consultant reviews decisions in Propozel UI:                  │
│     - Discusses with client (out-of-band)                         │
│     - Promotes accepted ones: validated                           │
│     - Edits language to fit client voice                          │
└────────────────────────────────────────────────────────────────────┘

┌─ SPRINT 5–6 — BRIEFING + CHAIRMAN VIEW ───────────────────────────┐
│ 15. Engagement Lead files Issue: "draft sprint-close briefing"    │
│     → Briefing Writer                                             │
│                                                                    │
│ 16. Briefing Writer wakes:                                        │
│     - GET sprint state + all validated content_items              │
│     - Synthesize narrative per consulting-method §M8 arc          │
│     - PATCH /rest/v1/sprints?id=eq.<id> setting                   │
│       executive_summary                                           │
│     - Write briefing-outline.md to engagements/<slug>/ (git)      │
│     - Write presenter-prep-<date>.md to git                       │
│                                                                    │
│ 17. Consultant reviews briefing in Propozel UI:                   │
│     - Edits executive_summary in their voice                      │
│     - Configures share view (audience, theme, scope) — manual     │
│     - Publishes share view: POST /rest/v1/share_views (UI button) │
│     - Sends share URL to chairman                                 │
└────────────────────────────────────────────────────────────────────┘

┌─ PRESENTATION — LIVE FEEDBACK LOOP ───────────────────────────────┐
│ 18. Chairman opens share view, presentation begins                │
│ 19. Consultant enables Presenter Mode in Propozel UI              │
│ 20. Consultant types live notes:                                  │
│     - "Chair pushed back on D-005 monthly default"                │
│     - "Board asked about EU data residency"                       │
│     Propozel stores each as Source type='observation'             │
│                                                                    │
│ 21. Discovery Scout webhook fires `source.created`                │
│     (with type='observation' from current presentation):          │
│     - Acknowledges capture in Paperclip Issue                     │
│     - Tags source with `captured_during: presentation`            │
│     - If observation suggests new finding: flags Finding Analyst  │
│                                                                    │
│ 22. AFTER presentation, Finding Analyst wakes:                    │
│     - Reviews flagged observations                                │
│     - Files post-presentation findings as new content_items       │
│     - Engagement Lead synthesises follow-up tasks for next sprint │
└────────────────────────────────────────────────────────────────────┘

┌─ SPRINT CLOSE — HAND-OFF ─────────────────────────────────────────┐
│ 23. Engagement Lead wakes (sprint close detection):               │
│     - PATCH sprint.status = 'closed'                              │
│     - POST new sprint with proposed focus                         │
│     - Compiles roll-up packet for human                           │
│ 24. Cycle repeats from step 6 for the new sprint                  │
└────────────────────────────────────────────────────────────────────┘
```

## W-rules — webhook contract (Propozel → Paperclip)

For real-time sync, Propozel can fire webhooks to Paperclip. The
Cloudflare Worker at `propozel.com/functions/api/webhook-out.ts` (to
be implemented if not already) hits Paperclip's webhook receiver.

### W1 — Webhook events Paperclip should care about

| Event | When fires | Paperclip action |
|---|---|---|
| `project.created` | New Propozel project | (informational; consultant manually triggers engagement-kickoff Issue) |
| `sprint.opened` | Sprint status → active | Engagement Lead wakes, plans sprint |
| `sprint.about_to_close` | 24h before sprint date_end | Engagement Lead triggers Briefing Writer |
| `content_item.validated` | Consultant promotes a finding to validated | Decision Strategist may wake to consider derivations |
| `content_item.needs_clarification` | Consultant demotes | Discovery Scout may wake to gather more sources |
| `source.created` (type=observation) | Presenter Mode active capture | Discovery Scout acknowledges + flags potentially-new findings |
| `share_view.about_to_present` | Consultant flags a presentation in <24h | Briefing Writer triggers final review packet |

### W2 — Paperclip webhook receiver

Endpoint: `https://nclerk.com/api/webhooks/propozel`
Auth: shared secret in HMAC signature header
Payload: standard Supabase webhook format

Receiver translates the event into a Paperclip Issue assigned to the
relevant agent. Implementation lives in n-clerk repo (separate from
this consult company repo).

### W3 — Idempotency

Propozel webhooks may fire multiple times. Each event includes
`event_id` (UUID). Paperclip dedupes on event_id before creating a new
Issue. See `propozel-integration` §P5.

## Auth + secrets summary

| Secret | Lives in | Used by |
|---|---|---|
| `PROPOZEL_SUPABASE_SERVICE_KEY` | Railway (n-clerk) | All agents in this company |
| `PROPOZEL_BASE_URL` | Railway | All agents |
| `PROPOZEL_DEFAULT_WORKSPACE_ID` | Railway (or per-engagement BRIEF) | Engagement Lead |
| `PROPOZEL_WEBHOOK_SECRET` | Railway + Propozel function env | Webhook receiver |
| `GEMINI_API_KEY` | Railway | All agents (LLM) |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (R2) | Railway | Source uploads (transcripts, attachments) |

Never commit any of these to git. Engagement workspace files (this
repo) only reference them as `${PROPOZEL_SUPABASE_SERVICE_KEY}` etc.

## What's NOT in scope (yet)

- **Real-time Cloudflare Worker handlers in Propozel that originate
  webhooks** — needs to be added to `conport` repo (`functions/api/`)
- **Paperclip-side webhook receiver route** — needs to be added to
  n-clerk's repo
- **Custom Cloudflare AI Gateway routing per engagement** (separate
  metadata header per sprint) — currently single gateway, single
  metadata block

These are roadmap items. For now, agents poll Propozel state on
heartbeat (30s) instead of receiving webhooks. Polling is functional
but slower; webhooks reduce sprint kickoff time from ~30s lag to
sub-second.
