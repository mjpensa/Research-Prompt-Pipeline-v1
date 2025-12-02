# Pipeline v4.0 — Production Ready

## What's New in v4

| Issue Fixed | How |
|-------------|-----|
| No output examples | Added concrete examples to P0, P1, P2, P3, P4 |
| Data lost in synthesis | Added "Data Preservation" rule + KEY DATA sections |
| P3→P4 type mapping unclear | Explicit TYPE → LAYOUT mapping table |
| P5 code bugs | Provided exact helper functions to copy |
| Document handling vague | Added document prioritization guidance in P1 |
| No error recovery | Added revision triggers: "Revise P2: [feedback]" |
| GT word limit too rigid | Changed to "15-25 words (max 30)" |
| "Box the GT" impossible | Changed to "Label the GT clearly" |
| Headline sequence buried | Moved to FIRST output (before slides) |
| No multi-audience support | Added "Primary Audience" dimension to P0 |
| Contradictory evidence | Added guidance in P2 for evidence vs. client assumptions |

---

## Files

| File | Purpose |
|------|---------|
| `00_Pipeline_Master.docx` | Shared rules — READ FIRST |
| `P0_Intake.docx` | Client brief → Research Brief |
| `P1_Analysis.docx` | Documents → Findings Report |
| `P2_Summary.docx` | Findings → Executive Summary + GT |
| `P3_Outline.docx` | Summary → Slide Outline |
| `P4_Blueprint.docx` | Outline → Visual Specification |
| `P5_Code.docx` | Blueprint → Python Code |

---

## Quick Start

### 1. Upload to Google Drive
Upload all 7 files to a folder.

### 2. Start Conversation
```
Read all prompts in my Google Drive folder "[name]".

Here's my client brief:
[paste brief]

Execute P0.
```

### 3. Provide Documents (for P1)
```
Proceed to P1. Here are my source documents:
[upload or paste documents]
```

### 4. Progress Through Pipeline
```
Proceed to P2
Proceed to P3
Proceed to P4
Proceed to P5
```

### 5. Run the Code
```bash
pip install python-pptx
python create_deck.py
# Then manually add charts where indicated
```

---

## Stage Flow

```
P0 (Intake)
    ↓ Research Brief
P1 (Analysis) ← User provides documents
    ↓ Findings Report + Key Data
P2 (Summary)
    ↓ Executive Summary + GT
P3 (Outline)
    ↓ Typed Slides + Headlines
P4 (Blueprint)
    ↓ Visual Spec + Layout Mapping
P5 (Code)
    ↓ Python code → .pptx file
```

---

## Revision Commands

| Command | Effect |
|---------|--------|
| `Revise P2: GT is too vague` | Revises P2 with feedback |
| `Redo P3` | Regenerates P3 from scratch |
| `Fix P5: [error message]` | Debugs Python code |
| `Continue` | Resumes truncated output |

---

## Key Data Flow

Numbers and facts flow through the pipeline:

```
P1: "Market: $847B, grew 23% CAGR (2020-2024)"
         ↓ (preserved in KEY DATA section)
P2: "Market reached $847B with 23% CAGR"
         ↓ (preserved in KEY DATA section)
P3: "Visual: Line chart $412B → $847B"
         ↓ (preserved in DATA FOR CHARTS)
P4: "Chart: LINE, Data: 2020:$412B, 2021:$507B..."
         ↓ (preserved in slide specs)
P5: bullets=["Data: $412B → $847B"]
```

**Never abstract numbers.** "Large market" loses information.

---

## Type → Layout Mapping

| P3 Type | P4 Layout | Use When |
|---------|-----------|----------|
| TITLE | title-only | Opening/closing slides |
| CONTEXT | title-bullets | Scene-setting |
| EVIDENCE | title-chart | Trends, comparisons |
| EVIDENCE | title-bignum | Single key statistic |
| SYNTHESIS | title-bullets | Insights, frameworks |
| RECOMMENDATION | title-bullets | Action items |
| CLOSE | title-only | Final slide |

---

## Output Expectations

| Stage | Target Length |
|-------|---------------|
| P0 | 300-500 words |
| P1 | 800-1,200 words |
| P2 | 600-900 words |
| P3 | 800-1,000 words |
| P4 | 1,000-1,200 words |
| P5 | 150-300 lines of code |

All stages should complete in 1-2 responses.

---

## After P5

The Python code creates a `.pptx` file with:
- ✅ All slides with correct layouts
- ✅ Assertion titles
- ✅ Bullet points
- ✅ Speaker notes attached
- ⚠️ Chart placeholders (add manually)
- ⚠️ Images/logos (add manually)

**Manual Steps** are listed at the end of P5 output.

---

*Pipeline v4.0 — Examples included, bugs reduced, data preserved*
