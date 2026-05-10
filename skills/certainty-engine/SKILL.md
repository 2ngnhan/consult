---
name: certainty-engine
description: >
  How agents score Certainty Units (CU) and position items on the Propozel
  hill chart. Read whenever an agent sets cu_tier, cu_value, novelty_rating,
  complexity_rating, dependency_rating, or implies a hill position. Cite
  C-rule when computing or rejecting a score.
---

# Certainty Engine — operating manual

Propozel's content_items have certainty fields that drive the Hill Chart
visualisation, the briefing narrative, and the validation flow. Computing
them by intuition produces inconsistent scores; this skill locks the
computation.

Source-of-truth schema (Propozel migration 018):
- `cu_tier`: S | A | B | C
- `cu_value`: float 0.0–1.0
- `novelty_rating`: 1–5
- `complexity_rating`: 1–5
- `dependency_rating`: 1–5
- `acceptance_criteria`: text — the falsification test

## C1 — When to score

Every `content_item` of type `finding`, `decision`, or `recommendation`
needs CU fields. Sources, observations, comments, action_items, open_questions
do NOT (they're evidence/process, not claims).

**Rule C1.1**: if you POST a finding/decision/recommendation without
`cu_value` set, expect Engagement Lead to reject. Score before POST.

## C2 — Three dimensions

Score each on a 1–5 scale. Higher = harder.

### Novelty (1 = well-known, 5 = unprecedented)

| Score | Meaning | Example |
|---|---|---|
| 1 | This is industry-standard, multiple comparables exist | "B2B SaaS buyers in AU prefer monthly contracts" — well documented |
| 2 | Mostly known, slight novel angle | "ANZ healthtech buyers specifically prefer monthly because of FY budget cycles" |
| 3 | Mix of known + new | "AI-augmented offshore squads can deliver at AU senior parity" |
| 4 | Mostly new, few comparables | "The Fellowship orchestration model as a productised category-of-one" |
| 5 | No precedent we can find | "Combining X + Y + Z in this specific stack is genuinely first" |

### Complexity (1 = simple linear claim, 5 = multi-causal interlock)

| Score | Meaning | Example |
|---|---|---|
| 1 | Single clean cause → effect | "Price increase → some churn" |
| 2 | 2–3 inputs, well-understood | "Buying motion is shaped by stage + sector + sponsorship" |
| 3 | Multiple inputs with feedback | "Engineering velocity affects fundraising which affects hiring which affects velocity" |
| 4 | Many inputs, contested causal direction | "What's driving the AI-tooling productivity gap closure" |
| 5 | Genuinely tangled — no clean isolation | "Why this whole market segment exists at this moment" |

### Dependencies (1 = standalone, 5 = depends on many other findings)

| Score | Meaning | Example |
|---|---|---|
| 1 | Standalone — doesn't rely on other findings | "X happened on Y date" |
| 2 | Depends on 1 prior finding | "Given F-005, we expect X" |
| 3 | Depends on 2–3 prior findings | "Combining F-003, F-007, F-012 implies X" |
| 4 | Depends on a stack of findings | "If our entire Sprint 2 thesis holds, X follows" |
| 5 | Depends on the whole engagement frame | "The engagement's strategic premise (re)defines X" |

## C3 — Computing `cu_value`

```
cu_value = 1.0 - (novelty_weight × novelty + complexity_weight × complexity + dependency_weight × dependency) / max_score
```

Where:
- `max_score` = 5 (the cap)
- weights default: novelty 0.4, complexity 0.4, dependency 0.2 (sums to 1.0)
- workspace can override weights via Propozel `copilot_settings.certainty_weights`

**Default formula in Python-pseudocode:**
```python
def cu_value(novelty, complexity, dependency, weights=None):
    w = weights or {"novelty": 0.4, "complexity": 0.4, "dependency": 0.2}
    raw = (w["novelty"] * novelty + w["complexity"] * complexity + w["dependency"] * dependency)
    # raw is on a 1–5 scale, normalize
    normalized = (raw - 1) / 4   # now 0.0–1.0, where higher means harder
    cu = 1.0 - normalized
    return round(cu, 2)
```

Examples:
- (novelty=2, complexity=2, dependency=1) → cu_value 0.83 (high certainty: well-known, simple, standalone)
- (novelty=3, complexity=3, dependency=2) → cu_value 0.55 (medium)
- (novelty=4, complexity=4, dependency=3) → cu_value 0.30 (low: novel + complex + many deps)
- (novelty=5, complexity=5, dependency=5) → cu_value 0.00 (we are guessing)

**Rule C3.1**: read `copilot_settings.certainty_weights` from Propozel
before computing if available; else use the default.

**Rule C3.2**: round to 2 decimals. Don't store `cu_value: 0.6231974…`.

## C4 — Mapping `cu_value` → `cu_tier`

| `cu_value` | `cu_tier` | Meaning |
|---|---|---|
| 0.80 – 1.00 | S | Confident — defensible without further work |
| 0.60 – 0.79 | A | Solid — minor stress test before chairman view |
| 0.40 – 0.59 | B | Working — needs validation work this sprint |
| 0.20 – 0.39 | C | Weak — needs significant evidence; do NOT derive decisions yet |
| 0.00 – 0.19 | (skip — never POST as finding) | This is a guess; surface as `assumption` content_item type instead |

**Rule C4.1**: if `cu_value < 0.20`, do NOT POST as type `finding`. POST as
type `assumption` with `validation_status: assumed`. Strategist can
later re-evaluate.

## C5 — Hill chart positioning

Propozel hill chart has 3 phases:

```
Uphill (problem-finding) → Peak (problem-known) → Downhill (problem-solving)
```

Position derives from `cu_value` + `validation_status`:

| `cu_value` | `validation_status` | Hill position |
|---|---|---|
| < 0.50 | unvalidated / needs_clarification | Uphill (still learning what we don't know) |
| 0.50 – 0.79 | unvalidated / needs_clarification | Approaching peak |
| ≥ 0.50 | validated | At peak (ready to act) |
| ≥ 0.50 | validated + has linked recommendation | Past peak, downhill (in execution) |
| any | assumed | Off the hill — flag for stress test |

**Rule C5.1**: items with `priority: high` and hill position "Uphill"
are the highest-leverage things to validate this sprint. Surface them
in sprint review packets.

**Rule C5.2**: never set hill position by hand. It's derived. Don't
write to it directly — set `cu_value` + `validation_status` and let
Propozel compute the visual.

## C6 — `acceptance_criteria` discipline

Every finding/decision/recommendation must answer:

> What evidence would make me change my mind?

Examples (good):
- "If 5+ ANZ buyers in next two interviews choose annual when given 20% discount, this finding is falsified."
- "If client engineering rejects Stripe webhook architecture for security reasons, this recommendation is reversed."
- "If competitor launches monthly-default pricing in next 90 days, this decision becomes table stakes (still correct, but no longer differentiating)."

Examples (bad — auto-reject):
- "If new evidence emerges" — too vague
- "If we're wrong" — circular
- "TBD" — unscoped
- "" empty — failed

**Rule C6.1**: empty or vague `acceptance_criteria` = the claim isn't
testable. Demote to `assumption`.
**Rule C6.2**: `acceptance_criteria` is what you'd commit to BEFORE
gathering more evidence. Don't write it after-the-fact to justify what
you already think.

## C7 — Stress-test trigger

Per `consulting-method` §M7, the strategist runs a stress test when:

- `cu_value < 0.50` AND `priority` ∈ {medium, high}
- A decision/recommendation derives from a finding with `cu_value < 0.60`
- Two findings in the same sprint contradict each other

**Rule C7.1**: stress-test results PATCH the finding's `cu_value`. They
do NOT create new findings (unless the stress test surfaced something
genuinely new — then a new finding is appropriate).

## C8 — Anti-patterns (auto-reject)

- `cu_value` set without computing via §C3 formula (intuitive guess)
- Tier mismatches value (e.g. `cu_tier: S` with `cu_value: 0.4`)
- Empty or vague `acceptance_criteria`
- Setting hill position directly (it's derived)
- Posting `cu_value: 0.0` as a finding (use `assumption` type instead)
- Writing CU on `source` or `observation` types (they don't get scored)
- Skipping CU on a finding because "it's obvious" (still score it; obvious findings will be near 1.0 and that's correct)
