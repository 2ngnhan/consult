---
name: consulting-method
description: >
  The consulting methodology this team operates by — 6-sprint cycle structure,
  evidence hierarchy, finding/decision/recommendation distinctions, validation
  states, stress-test patterns, briefing narrative templates. Read whenever
  an agent picks a content_item.type or writes the body. Cite by M-rule.
---

# TEST UPDATE 2026-05-11 Consulting method — operating manual

This is the methodology Propozel was designed for, the one this team
runs. Understanding the distinctions matters: misclassifying a finding
as a decision (or vice versa) breaks the whole evidence chain.

## M1 — The 6-sprint cycle

A consulting engagement runs as **6 sprints, ~2 weeks each = 12 weeks
end-to-end**. Each sprint has a focus.

| Sprint | Focus | Output emphasis |
|---|---|---|
| 1 | Setup + scope | Sources (initial desk research), open_question items |
| 2 | Discovery (depth) | Sources (interviews) + first findings (mostly cu_value < 0.5, uphill) |
| 3 | Synthesis | Findings hardening (cu_value rising), first decisions emerging |
| 4 | Validation + stress test | Findings reaching peak, first recommendations |
| 5 | Recommendations + roadmap | Recommendations dominate, decisions cluster |
| 6 | Chairman view + handover | Briefing artifacts, sprint executive summaries, follow-up items |

Engagements that run beyond 6 sprints are flagged for re-scoping —
either they should have been multi-engagement, or scope crept.

**Rule M1.1**: respect the sprint focus. Don't draft recommendations in
Sprint 2 unless directly requested by Engagement Lead — Sprint 2 work
is discovery, not action.

## M2 — Three claim types (the most-confused distinctions)

| Type | Asks | Verb | Has cu fields |
|---|---|---|---|
| `finding` | What's true? | "is" / "does" — present tense | Yes |
| `decision` | What will we choose? | "adopt" / "reject" — imperative | Yes |
| `recommendation` | What action should be taken? | "ship" / "migrate" — imperative + scope | Yes |
| `assumption` | What are we treating as true without evidence yet? | "is" — but flagged | Yes |
| `open_question` | What do we still need to learn? | "?" — interrogative | No |
| `action_item` | What needs to happen procedurally? | "schedule" / "review" — operational | No |

**Rule M2.1**: a finding is reality-shaped. "Buyers prefer monthly" is
finding. "We will price monthly" is decision. "Ship monthly checkout
by Sprint 4" is recommendation.

**Rule M2.2**: if you can't decide between finding/decision, ask: is the
sentence about WHAT IS or WHAT WE CHOOSE? Findings = is, decisions = choose.

**Rule M2.3**: assumptions are honest placeholders. Use them when the
evidence isn't there but the engagement needs to proceed. Mark explicitly
so they don't sneak into the chairman view as if validated.

## M3 — Evidence hierarchy

Every finding cites sources. Sources have tiers:

| Tier | Source kind | Weight |
|---|---|---|
| 1 — Direct | Client interviews, observed user sessions, client documents/data | High |
| 2 — Reputable analyst | Forrester, Gartner, ABS, AFR, peer-reviewed | Medium |
| 3 — Trade press | Industry blogs (named), AFR Tech, podcast transcripts | Lower-medium |
| 4 — Community | Founder X posts, LinkedIn quotes, public Slack | Low (cite as community signal) |
| ❌ — Reject | LLM-generated summaries, undated, content farms | Never |

**Rule M3.1**: a finding needs ≥ 2 sources to escape `assumed`.
**Rule M3.2**: if a finding's sources are all Tier 4, the finding is a
hypothesis dressed up. Mark `priority: medium` max and run discovery for
a Tier 1 or 2 source.
**Rule M3.3**: contradicting sources don't disqualify a finding —
acknowledge the contradiction explicitly in the `detail` field. Honest
disagreement is more credible than papering over.

## M4 — Validation states (Propozel `validation_status` field)

| State | Meaning | Who sets it |
|---|---|---|
| `unvalidated` | Drafted by agent or consultant, not yet stamped | Agents POST as this; consultant promotes |
| `validated` | Consultant accepts as ready-for-chairman | Consultant only |
| `needs_clarification` | Sources contradict or are insufficient | Agent or consultant |
| `assumed` | Treated as true without evidence; flagged | Agent (low cu_value) |

**Rule M4.1**: agents NEVER set `validated`. That's a human gate.
**Rule M4.2**: `needs_clarification` is set when stress test fails or
two findings clash. Triggers re-discovery.

## M5 — Interview structure (when discovery-scout drafts a guide)

```
Phase 1 — Opening (5 min)
  - Set context, confirm time, ask permission for note-taking
  - "We're working with <client> on <topic>. Helpful to learn from people in
    your situation. We'll use this anonymously unless you say otherwise."

Phase 2 — Background (10 min)
  - Their context: role, recent work, what's top-of-mind
  - Builds trust + gives you frame for later questions

Phase 3 — Core questions (25 min)
  - 3–5 open-ended questions max
  - Each starts with "Walk me through" / "Tell me about a time" / "What was the
    first time you noticed..."
  - For each: 2–3 probe directions ready (don't dig until they pause naturally)

Phase 4 — Wrap (5 min)
  - "What didn't I ask that I should have?"
  - "Anyone else we should talk to?"
  - State what we'll do with this conversation

Total: 45–60 min. Reject any guide that schedules > 60 min.
```

**Rule M5.1**: leading questions ("Don't you think X?") are auto-reject.
**Rule M5.2**: yes/no questions are wasted slots — convert to "tell me about".
**Rule M5.3**: never ask "what should we recommend?" of an interviewee. They
have context, not consulting authority. Synthesise yourself.

## M6 — Source confidentiality

| Confidentiality | What it means | Where it can go |
|---|---|---|
| `public` | Anything from the open web | Anywhere |
| `internal` | Internal notes, desk research synthesis | Propozel + S3, never share view to client |
| `confidential` | Client-shared but not for board | Propozel (RLS-restricted) + S3 |
| `client_confidential` | Sensitive (interview transcripts, contract terms) | S3 only; Propozel stores summary only |

**Rule M6.1**: source.metadata.confidentiality is required. Default
`internal` if unsure.
**Rule M6.2**: never include a `client_confidential` source in a share view.

## M7 — Stress test patterns

When triggered (per `certainty-engine` §C7), choose 1 pattern:

### M7.1 — Pre-mortem
"Imagine the recommendation has been live for 6 months and failed.
Write the failure post-mortem in 200 words. What was the cause?"

### M7.2 — Devil's advocate
"Find 3 specific reasons this finding could be wrong. For each, what
evidence would prove the alternative?"

### M7.3 — Falsifiability test
"Read the `acceptance_criteria`. Find evidence that the criteria has
been met for the OPPOSITE conclusion."

### M7.4 — Comparable failure
"Find a real engagement (ours or industry) where a similar finding led
to a recommendation that failed. Why?"

**Rule M7.5**: stress test results go in a comment on the original
finding/decision (per `propozel-integration` §P3.4) AND update the
finding's `cu_value` if findings shifted.

## M8 — Briefing narrative arcs

### M8.1 — Discovery arc (Sprint 1–2 brief)
"Here's what we set out to learn. Here's what we found that we didn't
expect. Here's what we still need to learn."

### M8.2 — Decision arc (Sprint 3–4 brief)
"Here's what we now believe. Here's the choice this implies. Here's
what we're choosing and what we're rejecting."

### M8.3 — Action arc (Sprint 5–6 brief)
"Here's the plan. Here's the owner + timeline. Here's how we'll know
it's working. Here's the fallback."

**Rule M8.6**: each briefing has ONE arc. Don't mix decision arc +
action arc in a single share view; either decisions are settled (move
to action arc) or they're not (stay in decision arc).

## M9 — Hill chart narrative

Each share view that includes the Hill Chart needs accompanying narrative
(briefing-writer §3). Pattern:

```
"This sprint moved <N> items past the peak: <highlight 1–2>. <N> items
moved backwards: <one with a reason — usually 'client signal contradicted
prior assumption'>. Items still uphill: <count + brief why>. Next sprint,
priority is <peak items in execution / uphill items needing validation>."
```

**Rule M9.1**: never describe hill movement as "good" or "bad". Backward
movement is sometimes the most valuable insight.

## M10 — Anti-patterns (auto-reject)

- Recommendation without a backing decision (chain: finding → decision → recommendation)
- Decision without backing findings (chain breaks)
- Finding stated as a recommendation ("We should…" — that's a recommendation, not a finding)
- Sprint 5/6 still drafting findings (should be hardening + recommending)
- Briefing that lists items rather than narrating them
- Stress test that confirmed what you already believed (you didn't actually try to break it)
- Treating LLM-generated content as a tier-2 source
- Interview transcripts shared in share view without consent flag in source.metadata
- Any artifact with `validation_status: validated` set by agent
