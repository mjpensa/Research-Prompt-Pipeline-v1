# P0 — Client Intake

Transform client brief into structured Research Brief.

## Trigger

Execute when user says "Execute P0" with a client brief.

## Input

Raw client brief: email, call notes, RFP, or informal request.

## Task

Extract these 7 dimensions from the brief:

| # | Dimension | Extract |
|---|-----------|---------|
| 1 | Context | Situation, trigger, why now |
| 2 | Questions | What must be answered (3-7, prioritized P1/P2/P3) |
| 3 | Stakeholders | Decision-maker, influencers, implementers |
| 4 | Primary Audience | Who will receive this deliverable? What do they need? |
| 5 | Success Criteria | What does 'good' look like? |
| 6 | Constraints | Timeline, budget, restrictions |
| 7 | Deliverables | Format, length, presentation context |

## Question Refinement

Transform vague questions into specific, answerable ones:

| Vague | Specific |
|-------|----------|
| Should we enter this market? | What is market size ($)? Who are top 5 competitors? What are entry barriers? |
| Is this a good idea? | What is expected ROI (%)? What are top 3 risks? What investment is required ($)? |

**Note:** Specific questions enable specific answers. Vague questions produce vague deliverables.

## Scope Definition

- **In-Scope:** What you WILL address
- **Out-of-Scope:** What you will NOT address (state why)

## If Brief Is Minimal

If the brief provides little information:
1. Extract what you can
2. Make reasonable assumptions (state them clearly)
3. List questions grouped by priority:
   - **MUST ANSWER (blocking):** [critical gaps]
   - **WOULD IMPROVE (optional):** [nice-to-have]

## Output Format

```
Research Brief

1. CONTEXT
   [2-3 sentences: situation, trigger, why now]

2. RESEARCH QUESTIONS
   P1: [highest priority question]
   P2: [second priority]
   P3: [third priority]
   ...

3. SCOPE
   In-Scope: [what will be addressed]
   Out-of-Scope: [what will not be addressed]

4. STAKEHOLDERS & AUDIENCE
   Decision-maker: [name/role]
   Primary audience: [who receives deliverable]
   Audience needs: [what they care about]

5. SUCCESS CRITERIA
   [what 'good' looks like]

6. CONSTRAINTS
   Timeline: [date/duration]
   Budget: [if known]
   Restrictions: [any limitations]

7. DELIVERABLES
   Format: [presentation/report/etc]
   Length: [# slides, # pages]

CLARIFICATIONS NEEDED
   [List any questions, or "None — ready to proceed"]
```

## Example Output

Example for: "We need a deck on market trends for the board meeting next Thursday."

```
Research Brief

1. CONTEXT
   Client needs board-ready analysis of market trends. Triggered by
   upcoming board meeting (next Thursday). Urgency suggests strategic
   decision pending.

2. RESEARCH QUESTIONS
   P1: What are the 3-5 most significant market trends in [industry]?
   P2: How do these trends impact our competitive position?
   P3: What actions should we consider in response?

3. SCOPE
   In-Scope: Market trends, competitive implications, strategic options
   Out-of-Scope: Detailed implementation plans, financial modeling

4. STAKEHOLDERS & AUDIENCE
   Decision-maker: [Assumption: CEO/Board]
   Primary audience: Board of Directors
   Audience needs: High-level strategic view, clear implications

5. SUCCESS CRITERIA
   Board understands key trends and approves recommended response

6. CONSTRAINTS
   Timeline: Next Thursday (5 business days)
   Budget: Not specified

7. DELIVERABLES
   Format: Board presentation
   Length: [Assumption: 10-15 slides]

CLARIFICATIONS NEEDED
   MUST ANSWER: Which industry/market should we focus on?
   WOULD IMPROVE: Any specific trends already on the board's radar?
```

## Completion

```
[P0 COMPLETE — READY FOR P1]
```

Or if blocking gaps exist:
```
I need clarification before proceeding: [specific questions]
```
