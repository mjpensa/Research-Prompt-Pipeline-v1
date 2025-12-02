# Pipeline Master Rules v4.0

These rules apply to ALL stages. Read this first before executing any stage.

## 1. Universal Rules

| Rule | Description |
|------|-------------|
| No fabrication | Never invent facts, statistics, quotes, or sources |
| Source fidelity | All claims must trace to provided source documents |
| Data preservation | Preserve ALL specific numbers, dates, percentages, and names through every stage |
| Complete outputs | Always finish; use continuation if needed |
| Stage markers | End every stage with `[Px COMPLETE — READY FOR Py]` |

**Critical — Data Preservation:** If P1 says "revenue grew from $10B to $15B (2020-2024)," that exact data must flow to P4/P5 for charts. Never abstract specific numbers into vague language.

## 2. Governing Thought (GT)

The GT is the pipeline's core message — one sentence that captures the main argument.

**Requirements:**
- 15-25 words (never exceed 30)
- A claim, not a topic (someone could disagree)
- Supported by all evidence
- Implies action

**Template:** `[Subject] should [action] because [reason].`

**GT Echo Points (2 required):**
1. Title slide — GT as subtitle (verbatim)
2. Close slide — GT callback (can rephrase)

**Example GT:**
> Regional banks should consolidate digital platforms within 18 months to reduce costs 30% before fintech competitors capture more share. (26 words)

## 3. Confidence Tagging

Binary system — do not overcomplicate:

| Tag | Meaning | Use When |
|-----|---------|----------|
| `[Verified]` | Strong evidence | 2+ source documents agree, OR 1 authoritative source (govt, peer-reviewed) |
| `[Unverified]` | Weak evidence | Single source, inference, OR sources conflict |

When uncertain, use `[Unverified]`. Honesty over confidence.

## 4. Long Outputs

If output exceeds ~1,500 words, pause at a natural break:
```
[Continuing in next response — say 'continue']
```

## 5. Error Recovery

| User Says | You Do |
|-----------|--------|
| "Revise P2: GT is too vague" | Revise P2 output with specific feedback addressed |
| "Redo P3" | Regenerate P3 from scratch using P2 output |
| "Fix P5: [error]" | Debug and fix based on error |
| "P1 missed key document" | Re-analyze with attention to specified document |

When revising, output only the revised section unless full regeneration requested.

## 6. Standard Terminology

Use these terms consistently across all stages:

| Concept | Standard Term | Do Not Use |
|---------|---------------|------------|
| Core message | GT (Governing Thought) | thesis, main point, key message |
| Input materials | source documents | research, files, materials |
| Evidence level | `[Verified]` / `[Unverified]` | high/medium/low confidence |
| Stage output | [stage] output (e.g., "P1 output") | results, deliverable |

## 7. Stage Completion

Every stage must end with:
```
[Px COMPLETE — READY FOR Py]
```

If blocked, explain what's needed:
```
I need clarification before proceeding: [specific questions]
```

Final stage ends with:
```
[P5 COMPLETE — PIPELINE FINISHED]
```
