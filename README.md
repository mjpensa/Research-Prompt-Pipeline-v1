# Research Prompt Pipeline v4.1

A 6-stage prompt pipeline that transforms client briefs into polished PowerPoint presentations using Claude AI. **No coding required.**

## What's New in v4.1

| Change | Benefit |
|--------|---------|
| Converted all prompts to Markdown | Claude reads them directly from Google Drive or GitHub |
| Modular architecture with Router | Each stage loads independently (no context overload) |
| Replaced Python with HTML/JS output | No Python installation needed |
| Browser-based PPTX generation | Just open HTML file and click to download |
| Fully editable output | Edit in PowerPoint, Google Slides, or Keynote |

---

## Files

| File | Purpose |
|------|---------|
| `00_Router.md` | Routes commands to correct stage — READ THIS FIRST |
| `00_Master_Rules.md` | Shared rules, GT definition, terminology |
| `P0_Intake.md` | Client brief → Research Brief |
| `P1_Analysis.md` | Documents → Findings Report |
| `P2_Summary.md` | Findings → Executive Summary + GT |
| `P3_Outline.md` | Summary → Slide Outline |
| `P4_Blueprint.md` | Outline → Visual Specification |
| `P5_HTML_Generator.md` | Blueprint → Self-contained HTML file |

---

## Quick Start

### 1. Upload to Google Drive or GitHub

Upload all `.md` files to a folder Claude can access.

### 2. Start Conversation with Claude

```
Read all the markdown files in my [Google Drive folder / GitHub repo] "[name]".

Here's my client brief:
[paste your brief]

Execute P0.
```

### 3. Provide Source Documents (for P1)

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

### 5. Generate Your Presentation

After P5, Claude outputs an HTML file. To use it:

1. **Copy** Claude's HTML output
2. **Save** as `presentation.html` on your computer
3. **Open** the file in any web browser (Chrome, Safari, Firefox, Edge)
4. **Click** the "Download Presentation" button
5. **Open** the downloaded `.pptx` file in PowerPoint or Google Slides

---

## Pipeline Flow

```
P0 (Intake)
    ↓ Research Brief
P1 (Analysis) ← User provides source documents
    ↓ Findings Report + Key Data
P2 (Summary)
    ↓ Executive Summary + GT
P3 (Outline)
    ↓ Typed Slides + Headlines
P4 (Blueprint)
    ↓ Visual Specification
P5 (HTML Generator)
    ↓ Self-contained HTML file
    ↓ User opens in browser → clicks button
    ↓ Downloads polished .pptx file
```

---

## Revision Commands

| Command | Effect |
|---------|--------|
| `Revise P2: GT is too vague` | Revises P2 with your feedback |
| `Redo P3` | Regenerates P3 from scratch |
| `Continue` | Resumes truncated output |

---

## Key Concepts

### Governing Thought (GT)

The core message of your presentation — one sentence (15-25 words) that:
- Makes a claim (not just a topic)
- Is supported by evidence
- Implies action

**Template:** `[Subject] should [action] because [reason].`

**Example:**
> Regional banks should invest $15-20M in digital platform modernization by Q4 2026 to prevent 25% customer attrition.

### Data Preservation

Numbers flow through every stage:

```
P1: "Market: $847B, grew 23% CAGR (2020-2024)"
         ↓
P2: "Market reached $847B with 23% CAGR"
         ↓
P3: "Visual: Line chart $412B → $847B"
         ↓
P4: "Chart: LINE, Data: 2020:$412B, 2021:$507B..."
         ↓
P5: Chart placeholder with data in speaker notes
```

**Never abstract numbers.** "Large market" loses information.

---

## Output: What You Get

The final `.pptx` file includes:

- ✅ All slides with correct layouts
- ✅ Assertion titles (claims, not labels)
- ✅ Formatted bullet points
- ✅ Large numbers for impact (bignum slides)
- ✅ Speaker notes attached to each slide
- ✅ Professional color scheme
- ⚠️ Chart placeholders (data in speaker notes — add manually)
- ⚠️ Logo placeholder (add manually)

### After Download

1. Open in PowerPoint or Google Slides
2. Replace chart placeholders with actual charts (data provided in notes)
3. Add your company logo
4. Adjust brand colors if needed
5. Present!

---

## Slide Type Reference

| P3 Type | P4/P5 Layout | Use When |
|---------|--------------|----------|
| TITLE | title-only | Opening slide with GT as subtitle |
| CONTEXT | title-bullets | Setting the scene, background |
| EVIDENCE | title-chart | Trends, comparisons, multiple data points |
| EVIDENCE | title-bignum | Single key statistic for impact |
| SYNTHESIS | title-bullets | Insights, frameworks, "aha" moments |
| RECOMMENDATION | title-bullets | Action items, the ask |
| CLOSE | title-only | Final slide with GT callback |

---

## Target Output Lengths

| Stage | Target |
|-------|--------|
| P0 | 300-500 words |
| P1 | 800-1,200 words |
| P2 | 600-900 words |
| P3 | 800-1,000 words |
| P4 | 1,000-1,200 words |
| P5 | Complete HTML file (varies by slide count) |

---

## Requirements

- **Claude AI** with access to your files (Claude.ai, API, or Claude Code)
- **Web browser** (any modern browser: Chrome, Safari, Firefox, Edge)
- **PowerPoint, Google Slides, or Keynote** for editing the final presentation

No Python, Node.js, or coding knowledge required.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Claude doesn't see all files | Make sure all `.md` files are in the same folder |
| HTML file doesn't download PPTX | Check browser console for errors; try Chrome |
| Slides look different than expected | Open in PowerPoint (most accurate) vs Google Slides |
| Claude output got cut off | Say "Continue" to resume |

---

*Pipeline v4.1 — No code required, browser-based PPTX generation*
