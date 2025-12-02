# P4 — Deck Blueprint

Create visual specification for P5 code generation.

## Trigger

Execute when user says "Proceed to P4" after P3 completion.

## Input

From P3: Slide Outline with typed slides, assertion titles, and notes.

## Task

Transform outline into a visual specification that P5 can use to generate the HTML/JavaScript code.

This is a BLUEPRINT: detailed enough to code from, readable by humans.

## Type → Layout Mapping

Map each P3 slide type to a P5 layout:

| P3 Type | P4 Layout | Structure |
|---------|-----------|-----------|
| TITLE | title-only | Centered title (44pt) + subtitle (24pt) |
| CONTEXT | title-bullets | Title top, 3-4 bullets below |
| EVIDENCE (chart) | title-chart | Title top, chart placeholder (60% of slide) |
| EVIDENCE (stat) | title-bignum | Title top, large number centered (96pt) |
| SYNTHESIS | title-bullets | Title top, bullets or key insight |
| RECOMMENDATION | title-bullets | Title top, action bullets |
| CLOSE | title-only | Centered title + GT callback subtitle |

**Decision rule for EVIDENCE:** If slide features one key number, use `title-bignum`. If multiple data points or trend, use `title-chart`.

## Color Scheme

Define 3 colors (hex codes):
- **Primary:** Titles, emphasis
- **Secondary:** Body text, bullets
- **Accent:** Key numbers, highlights, chart emphasis

If user provided brand colors, use those. Otherwise use professional defaults:
```
Primary:   #1565C0 (blue)
Secondary: #333333 (dark gray)
Accent:    #E65100 (orange)
```

## Output Format

### Part 1: Deck Overview

```
DECK OVERVIEW
Title: [Presentation title]
Subtitle (GT): [Governing Thought]
Slides: [total count]
Colors: Primary #XXXXXX | Secondary #XXXXXX | Accent #XXXXXX
Fonts: Title: Arial Bold | Body: Arial
```

### Part 2: Slide Specifications

For each slide:
```
---
SLIDE [N]: [Layout]
Title: [exact title text]
Subtitle: [if applicable]
Content:
  • [bullet 1]
  • [bullet 2]
Chart: [if applicable — type + data]
Notes: [speaker notes]
---
```

## Chart Specifications

For slides with charts, specify clearly for P5:

```
Chart: BAR
Data:
  - 2020: $412B
  - 2021: $507B
  - 2022: $624B
  - 2023: $768B
  - 2024: $847B
Highlight: 2024 bar in accent color
Label: "23% CAGR"
```

Simple charts only. For complex visualizations, note: `[MANUAL: detailed chart needed]`

## Example Output

```
DECK OVERVIEW
Title: Digital Banking Strategy 2026
Subtitle (GT): Regional banks should invest $15-20M in digital
              platform modernization by Q4 2026 to prevent
              25% customer attrition.
Slides: 6
Colors: Primary #1565C0 | Secondary #333333 | Accent #E65100
Fonts: Title: Arial Bold | Body: Arial

---
SLIDE 1: title-only
Title: Digital Banking Strategy 2026
Subtitle: Regional banks should invest $15-20M in digital platform
         modernization by Q4 2026 to prevent 25% customer attrition.
Notes: Welcome everyone. Today we cover the case for digital
       investment and our recommended path forward.
---
SLIDE 2: title-chart
Title: Digital banking grew 23% annually to reach $847B
Content:
  • Global market doubled in 4 years
  • US represents 37% ($312B)
Chart: LINE
Data:
  - 2020: $412B
  - 2021: $507B
  - 2022: $624B
  - 2023: $768B
  - 2024: $847B
Label: "23% CAGR" callout
Notes: Emphasize growth acceleration. Q: How does US compare?
       Answer: US is $312B, growing slightly faster at 25%.
---
SLIDE 3: title-bignum
Title: Three players control 62% of US market
BigNumber: 62%
Subtext: Chase (28%) + BofA (19%) + Wells Fargo (15%)
Notes: Key insight: concentration is high but declining.
       Down 4 points since 2022. Opportunity exists.
---
```

## Length Guidance

Target: ~100 words per slide spec.
Total: ~1,000-1,200 words for 10-12 slides.

If long, pause:
```
[Continuing — say 'continue']
```

## Completion

```
[P4 COMPLETE — READY FOR P5]
```
