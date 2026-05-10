---
schema: agentcompanies/v1
kind: company
slug: consult
name: Digital Product Consulting
description: >
  Operating team that runs strategic + product-discovery consulting engagements
  end-to-end. Reads Propozel project state, gathers sources and runs analysis,
  drafts findings + decisions + recommendations, assembles briefing artifacts,
  and syncs every output back into Propozel as the system of record. Designed
  to work as the agent backend for any project running on propozel.com.
version: 0.1.0
license: proprietary
tags:
  - consulting
  - product-discovery
  - strategy
  - propozel
metadata:
  parent_org: NAUCode
  primary_language: en
  approval_required: true
  system_of_record: propozel
  artifact_storage: s3
  default_currency: AUD
---

# Digital Product Consulting

This company is the **agent layer** that operates underneath the Propozel
consulting platform. Propozel (`propozel.com`) holds the canonical project
state — sprints, content_items (findings/decisions/recommendations/etc.),
sources, share-views, certainty units, hill chart positions. The team here
reads that state via API, does the actual consulting work, and writes
artifacts back into Propozel so consultants and clients see them in the
familiar UI.

## Architecture in one sentence

> Propozel is the system of record. This company is the system of work.

```
Client (chairman, board)            Consultant (human operator)
       ▲                                  ▲
       │ briefing share view              │ Propozel UI (workspace)
       │                                  │
       └─────────── propozel.com ─────────┘
                       │
                       │ Supabase REST + RLS
                       │
       ┌───────────────┼─────────────────────┐
       │               │                     │
       ▼               ▼                     ▼
   sources       content_items          sprints
   (uploads,     (findings,             (6-cycle plan,
    transcripts,  decisions,             executive summary)
    observations) recommendations,
                  certainty units)

       ▲               ▲                     ▲
       │               │ Paperclip agents POST artifacts
       │               │
       └───────────────┴─────────────────────┘
                       │
                  ┌────┴────┐
                  │ Paperclip │
                  │ (n-clerk)│
                  │  consult │
                  │  company │
                  └──────────┘
```

## Charter

For each Propozel project this team is assigned, run the 6-sprint cycle
as defined in the `consulting-method` skill: discover, analyse, decide,
brief, present, follow up. Every artifact — finding, decision,
recommendation, source, briefing slide — gets POSTed into Propozel via
the API contract in the `propozel-integration` skill, never created
solely in our local workspace.

The consultant (human) remains the named author on Propozel. Agents
attribute via `created_by: 'agent:<slug>'` and the consultant promotes,
edits, validates before share view.

## Operating model

```
Human Operator (consultant)
        │
        ▼
Engagement Lead  ─── reads Propozel project state, plans the sprint,
        │             decomposes into agent tasks, gates outputs back to
        │             Propozel, runs Friday rollup
        │
        ├── Discovery Scout      → sources, interview prep, transcripts
        ├── Finding Analyst      → findings + certainty scores + hill positions
        ├── Decision Strategist  → decisions + recommendations + stress tests
        └── Briefing Writer      → share-view-ready packets, presenter prep
```

Every agent has the `propozel-integration` skill. The Engagement Lead is
the only role that opens or closes a sprint in Propozel; specialists only
write content within an open sprint.

## Skills attached

- **`propozel-integration`** — Supabase REST endpoints, content schema,
  validation rules, RLS-safe write patterns, idempotency keys, retry policy.
  Authoritative when an agent needs to POST/PATCH anything in Propozel.
- **`certainty-engine`** — Certainty Unit dimensions (novelty, complexity,
  dependencies), score computation, hill-chart positioning rules, when to
  request stress tests. Authoritative for `cu_tier`, `cu_value`,
  `acceptance_criteria` fields.
- **`consulting-method`** — 6-sprint cycle structure, validation states,
  evidence hierarchy, finding/decision/recommendation distinction, briefing
  narrative patterns. Authoritative for which content_item.type to choose
  and how to write the body.

## Integrations folder

`integrations/master-workflow.md` — end-to-end flow from project kickoff
through chairman briefing, with which actor does what at each step.

`integrations/propozel-api.md` — concrete examples of every API call,
auth pattern, common errors.

## Engagement folder convention

Each Propozel project we serve gets a directory under
`engagements/<propozel-project-slug>/`. Slug matches the Propozel
project's `slug` field exactly so the cross-reference is unambiguous.

```
engagements/<propozel-project-slug>/
├── BRIEF.md                ← initial scoping, signed by human
├── sprint-1-plan.md        ← what we're going to do this sprint
├── sources-log.md          ← what was gathered (anonymised summaries)
├── findings-draft.md       ← before POSTing to Propozel
├── stress-test-log.md      ← what we tried to break
├── briefing-outline.md     ← share-view structure
└── README.md               ← engagement state, last-touched, next gate
```

**Real client name + sensitive data + raw transcripts** go to S3
(`s3://n-clerk-storage/consult/<project-slug>/`). Git artifacts are
anonymised summaries only.

## Governance

| Action | Approval gate |
|---|---|
| Draft findings/decisions/recommendations locally | none |
| POST drafts to Propozel as `validation_status: unvalidated` | none — that's normal flow |
| Mark a Propozel item `validated` | human consultant only |
| Open / close a sprint in Propozel | Engagement Lead (after human OK) |
| Publish share view (chairman view) | human consultant only |
| Send any external email / message to client | human consultant only |
| Spend > AUD $50 external API per task | Engagement Lead sign-off |
| Add a real client name / contact info to git | **forbidden** — must use S3 |

## What humans must NOT delegate

- Final validation of any finding (`validation_status: validated`)
- Sign-off on share view before client presentation
- Verbal commitments made in client meetings
- Pricing decisions outside the standard rate card
- Engagement scope changes (those amend the BRIEF.md)
- Any client communication

## What humans should delegate

- Desk research on industry context
- Interview guide drafts
- Transcript clean-up + speaker attribution
- First-pass synthesis from sources to findings
- Certainty score initial estimates
- Hill chart positioning heuristics
- Briefing slide outlines + narrative arcs
- Stress-test counter-arguments + edge cases
- Cross-sprint roll-ups + executive summaries
