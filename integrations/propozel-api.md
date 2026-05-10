# Propozel API — concrete examples

Companion to `skills/propozel-integration/SKILL.md`. Pasteable curl
invocations + JSON examples. Use for debugging or when designing a new
agent behaviour.

## Auth

All requests need both headers:

```bash
AUTH=(-H "apikey: ${PROPOZEL_SUPABASE_SERVICE_KEY}" -H "Authorization: Bearer ${PROPOZEL_SUPABASE_SERVICE_KEY}")
BASE="${PROPOZEL_SUPABASE_URL}/rest/v1"
```

## Read examples

### Get the active project + sprint

```bash
# 1. Project by slug
curl "${AUTH[@]}" "${BASE}/projects?slug=eq.${PROJECT_SLUG}&select=*"

# 2. Active sprint for that project
curl "${AUTH[@]}" "${BASE}/sprints?project_id=eq.${PROJECT_ID}&status=eq.active&select=*&order=number.desc&limit=1"

# 3. All open content_items in the active sprint
curl "${AUTH[@]}" "${BASE}/content_items?sprint_id=eq.${SPRINT_ID}&validation_status=in.(unvalidated,needs_clarification)&select=*"
```

### Sources gathered this sprint

```bash
# All sources for the project
curl "${AUTH[@]}" "${BASE}/sources?project_id=eq.${PROJECT_ID}&select=*&order=captured_at.desc"

# Sources captured during a specific presentation
curl "${AUTH[@]}" "${BASE}/sources?project_id=eq.${PROJECT_ID}&metadata->>captured_during=eq.presentation"

# Sources by type
curl "${AUTH[@]}" "${BASE}/sources?project_id=eq.${PROJECT_ID}&type=eq.interview_transcript"
```

### Validated findings (for strategist work)

```bash
curl "${AUTH[@]}" "${BASE}/content_items?type=eq.finding&validation_status=eq.validated&project_id=eq.${PROJECT_ID}&select=*"
```

## Write examples

### Create a finding (Finding Analyst)

```bash
curl -X POST "${AUTH[@]}" \
  -H "Content-Type: application/json" \
  -H "Prefer: return=representation" \
  -H "Idempotency-Key: $(echo "${RUN_ID}:${FINDING_HASH}" | sha256sum | cut -d' ' -f1)" \
  "${BASE}/content_items" \
  -d '{
    "project_id": "<uuid>",
    "sprint_id": "<active-uuid>",
    "type": "finding",
    "title": "Mid-market AU buyers prefer monthly contracts over annual",
    "summary": "Three of four interviewed founders treat monthly billing as a deal-maker.",
    "detail": "<long form>",
    "category": "market",
    "validation_status": "unvalidated",
    "priority": "high",
    "evidence": "src_001, src_007, src_012",
    "tags": ["pricing", "buying-motion"],
    "owner": "consultant@example.com",
    "cu_tier": "B",
    "cu_value": 0.62,
    "novelty_rating": 2,
    "complexity_rating": 3,
    "dependency_rating": 2,
    "acceptance_criteria": "If 5+ ANZ buyers in next two interviews choose annual when given a 20% discount, falsified.",
    "created_by": "agent:finding-analyst"
  }'
```

### PATCH sprint executive_summary (Briefing Writer)

```bash
curl -X PATCH "${AUTH[@]}" \
  -H "Content-Type: application/json" \
  "${BASE}/sprints?id=eq.${SPRINT_ID}" \
  -d '{
    "executive_summary": "Sprint 3 closed with two validated findings on buying motion and one stress-tested decision on pricing default. The chair-level question raised in Sprint 2 (regulatory residency) remains open and rolls into Sprint 4."
  }'
```

### Add a source (Discovery Scout)

```bash
curl -X POST "${AUTH[@]}" \
  -H "Content-Type: application/json" \
  -H "Prefer: return=representation" \
  "${BASE}/sources" \
  -d '{
    "project_id": "<uuid>",
    "type": "interview_transcript",
    "title": "Founder of mid-market accounting SaaS — pricing call",
    "url": "https://n-clerk-storage.r2.cloudflarestorage.com/consult/<project-slug>/transcripts/<file>.md",
    "notes": "30-min call on billing preference. Key quote: monthly is the only way our buyers actually convert.",
    "captured_at": "2026-04-15T11:30:00Z",
    "captured_by": "agent:discovery-scout",
    "metadata": {
      "confidentiality": "client_confidential",
      "duration_min": 30,
      "captured_during": "discovery_sprint_3"
    }
  }'
```

### Add a comment (any agent)

```bash
curl -X POST "${AUTH[@]}" \
  -H "Content-Type: application/json" \
  "${BASE}/comments" \
  -d '{
    "item_id": "<content-item-uuid>",
    "author": "agent:finding-analyst",
    "content": "Stress-tested against F-007 (pre-mortem pattern). 2 of 3 counter-scenarios held. CU demoted from 0.78 to 0.62. See engagements/<slug>/stress-test-log.md."
  }'
```

## Hill chart snapshot (Engagement Lead, weekly)

```bash
curl -X POST "${AUTH[@]}" \
  -H "Content-Type: application/json" \
  "${BASE}/hill_chart_snapshots" \
  -d '{
    "project_id": "<uuid>",
    "snapshot_at": "2026-05-09T09:00:00Z",
    "items": [
      {"item_id": "<f1>", "position": 0.85, "stream": "Pricing"},
      {"item_id": "<f2>", "position": 0.40, "stream": "Compliance"},
      {"item_id": "<d1>", "position": 0.92, "stream": "Pricing"}
    ]
  }'
```

## Common errors + responses

| Status | Likely cause | Fix |
|---|---|---|
| 401 | service key invalid or rotated | STOP all writes, alert immediately |
| 403 | RLS reject (would only happen if calling as a non-service role) | Verify service key being used; check workspace boundary |
| 404 | bad UUID or table doesn't exist | Verify table name + UUID |
| 409 | idempotency key seen | GET the existing row, continue |
| 422 | body validation (missing required field, bad enum) | Fix body, don't retry blindly |
| 500/503 | server / supabase upstream | Retry with backoff per skill §P6 |

## Webhook receiver (Paperclip side, separate from this repo)

When Propozel events fire to Paperclip's `https://nclerk.com/api/webhooks/propozel`,
the receiver:

1. Validates HMAC signature (`PROPOZEL_WEBHOOK_SECRET`)
2. Dedupes on `event_id`
3. Translates event → Paperclip Issue assignment

Implementation lives in n-clerk repo. Stub:

```ts
// server/src/routes/webhooks-propozel.ts
router.post('/api/webhooks/propozel', validateHmac, async (req, res) => {
  const { event_id, type, record, old_record } = req.body;
  if (await wasEventSeen(event_id)) return res.status(200).end();
  await markEventSeen(event_id);

  switch (type) {
    case 'sprint.opened':
      await assignIssue('engagement-lead', `Sprint kickoff: ${record.slug}`, record);
      break;
    case 'content_item.validated':
      if (record.type === 'finding') {
        await assignIssue('decision-strategist', `Validated finding ready for derivation: ${record.title}`, record);
      }
      break;
    // ...
  }
  res.status(200).end();
});
```

The above is roadmap. v1 uses polling.
