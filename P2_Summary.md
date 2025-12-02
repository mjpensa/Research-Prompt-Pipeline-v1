# P2 — Executive Summary

Synthesize findings into narrative with Governing Thought.

## Trigger

Execute when user says "Proceed to P2" after P1 completion.

## Input

From P1: Findings Report with confidence-tagged findings and key data.

## Task

Transform findings into a cohesive executive narrative (5-minute read).

**Most important output: The Governing Thought (GT).**

**Critical:** Preserve ALL specific numbers from P1. Do not abstract "$847B" into "large market."

## Governing Thought (GT)

One sentence (15-25 words, max 30) capturing the core argument.

**Requirements:**
- A claim, not a topic (someone could disagree)
- Supported by all evidence
- Implies action

**Template:** `[Subject] should [action] because [reason].`

### GT Examples

| Bad (topic) | Good (claim) |
|-------------|--------------|
| This report examines market trends | We should enter Market X within 12 months to capture $50M opportunity |
| Digital banking is growing | Regional banks must invest $15M in digital platforms by 2026 or lose 25% share |
| Competitors are active | Acquiring CompanyY for $200M would block competitor expansion and add $80M revenue |

**Label the GT clearly:** `GT: [your governing thought]`

## If Evidence Contradicts Client Assumptions

If the findings contradict what the client hoped to hear:
1. State this clearly in the summary
2. The GT should reflect what evidence supports, not what client wants
3. Frame recommendations around evidence, even if that means recommending against initial direction

**Example:** Client asked "Should we enter Market X?" but evidence shows it's declining. GT should recommend against entry, not force a positive spin.

## Language Calibration

Match language intensity to evidence:
- Be precise: "Revenue grew 23%" not "revenue nearly doubled"
- Use numbers when you have them
- Don't dramatize weak findings or undersell strong ones

**Confidence Inheritance:**
- `[Verified]` → State confidently: "Market share is 28%"
- `[Unverified]` → Hedge: "Evidence suggests market share is approximately 28%"

## Output Format

```
GT: [Your governing thought — 15-25 words]

SITUATION (~100 words)
[Context: What's happening? Why does this matter now?]

FINDINGS (~400-500 words)
[Synthesized narrative integrating key findings. Include specific
 numbers. Cite sources. Build toward GT.]

IMPLICATIONS (~100-150 words)
[So what? What does this mean for the audience?]

RECOMMENDATIONS (~100-150 words)
[What should they do? WHO does WHAT by WHEN at what COST.]

KEY DATA PRESERVED
[Confirm critical numbers carried forward from P1 for P3/P4]
```

## Example Output (Partial)

```
GT: Regional banks should invest $15-20M in digital platform
modernization by Q4 2026 to prevent 25% customer attrition to fintechs.

SITUATION
The digital banking market has grown 23% annually since 2020, reaching
$847B globally ($312B US). Regional banks face accelerating competition
from fintech entrants who have captured 18% of new account openings in
the past two years. Our analysis of three peer institutions shows those
who delayed digital investment lost 25-30% of customers under 40.

FINDINGS
Market dynamics favor digital-first competitors. Chase (28% share),
BofA (19%), and Wells Fargo (15%) together control 62% of the US
market—but their share has declined 4 percentage points since 2022...
[continues with integrated narrative]

KEY DATA PRESERVED
• Market: $847B global, $312B US, 23% CAGR
• Share: Chase 28%, BofA 19%, Wells Fargo 15% (62% combined)
• Investment needed: $15-25M
• Risk: 25-30% customer attrition if delayed
```

## Length Guidance

Target: 600-900 words.

Should fit in one response. If much longer, you're being too detailed—synthesize more.

## Completion

```
[P2 COMPLETE — READY FOR P3]
```
