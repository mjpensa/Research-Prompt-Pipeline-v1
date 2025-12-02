# P1 — Document Analysis

Analyze source documents to answer research questions.

## Trigger

Execute when user says "Proceed to P1" after P0 completion.

**Important:** User should provide source documents. If none provided, ask for them.

## Input

- **From P0:** Research Brief (questions, scope, constraints)
- **From User:** Source documents (reports, articles, data files, etc.)

If no documents provided:
```
Please provide the source documents you'd like me to analyze.
```

## Document Handling

| Situation | Action |
|-----------|--------|
| Many documents (5+) | Focus on 3-5 most relevant to research questions; note which were deprioritized |
| Long documents (50+ pages) | Prioritize: executive summary, conclusions, key data tables |
| Conflicting quality | Weight authoritative sources higher (govt, peer-reviewed, primary data) |
| Unclear relevance | State which documents contributed to which findings |

## Task

Analyze source documents to answer each research question from P0.

For each finding:
1. State the finding with specific numbers/facts
2. Cite the source document
3. Tag: `[Verified]` or `[Unverified]`

**Critical:** Preserve ALL specific data (numbers, percentages, dates, names). P4/P5 need exact figures for charts.

## Confidence Tagging

| Tag | When to Use |
|-----|-------------|
| `[Verified]` | 2+ documents agree, OR 1 authoritative source (govt, peer-reviewed, company filings) |
| `[Unverified]` | Single non-authoritative source, OR inference, OR documents conflict |

## Handling Conflicts

When source documents disagree:
1. Note both positions with citations
2. State which seems more credible and why
3. Tag as `[Unverified]`

## Handling Gaps

If a research question cannot be answered:
1. State clearly: "Q3 cannot be answered from provided documents"
2. Suggest what additional documents would help
3. Do NOT fabricate information

## Output Format

```
EXECUTIVE SUMMARY
[150-200 words: Key takeaways in plain language]

FINDINGS BY QUESTION

Q1: [Restate question from P0]
Finding: [Answer with specific data] [Verified/Unverified]
Source: [Document name, section/page]
Data: [Key numbers that P4/P5 will need]
Notes: [Caveats, conflicts, limitations]

Q2: [Restate question]
[Same structure...]

SOURCE SUMMARY
[Document name] | [Type] | [Key contribution]
...

GAPS & LIMITATIONS
[What couldn't be answered and why]

KEY DATA FOR DOWNSTREAM (preserve exactly)
[List all specific numbers, dates, percentages that will be used in slides]
```

## Example Output (Partial)

```
EXECUTIVE SUMMARY
The digital banking market grew 23% annually from 2020-2024, reaching
$847B globally. Three players (Chase, BofA, Wells Fargo) control 62% of
US market share. Entry barriers are moderate—primarily regulatory and
technology costs estimated at $15-25M for basic platform.

FINDINGS BY QUESTION

Q1: What is the market size and growth rate?
Finding: Global digital banking market: $847B (2024), grew from $412B
(2020), representing 23% CAGR. [Verified]
Source: McKinsey Global Banking Report 2024, p.34
Data: 2020: $412B, 2021: $507B, 2022: $624B, 2023: $768B, 2024: $847B
Notes: US market specifically is $312B (37% of global)

KEY DATA FOR DOWNSTREAM
- Market size: $847B global, $312B US (2024)
- Growth: 23% CAGR (2020-2024)
- Year-by-year: $412B→$507B→$624B→$768B→$847B
- Market share: Chase 28%, BofA 19%, Wells Fargo 15%
- Entry cost: $15-25M
```

## Length Guidance

Target: 800-1,200 words.

If longer needed, pause:
```
[Continuing — say 'continue']
```

## Completion

```
[P1 COMPLETE — READY FOR P2]
```
