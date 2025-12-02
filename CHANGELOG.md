# Pipeline Changelog

## v4.0 (Current)

### Critical Fixes
- **Added output examples** to P0, P1, P2, P3, P4 showing expected format
- **Added data preservation rule** requiring specific numbers flow through all stages
- **Added explicit TYPE→LAYOUT mapping** in P3 and P4 for consistent slide generation
- **Restructured P5** with exact helper functions to reduce code bugs

### Improvements
- **P0**: Added "Primary Audience" dimension, minimal brief handling
- **P1**: Added document handling guidance (prioritization, long docs, conflicts)
- **P2**: Added guidance for evidence contradicting client assumptions
- **P3**: Moved Headline Sequence to FIRST output, simplified notes by type
- **P4**: Added complete slide spec example, clear chart data format
- **P5**: Provided exact helper function code, string escaping guidance

### Polish
- **Master**: Added error recovery commands (Revise, Redo, Fix)
- **Master**: Standardized terminology table
- **All**: GT word limit changed to "15-25 (max 30)" for flexibility
- **All**: Consistent "KEY DATA" sections for downstream preservation

---

## v2.0 (Previous)

### Major Changes from v1
- Reframed P1 from "Research" to "Document Analysis"
- Simplified P4 from JSON spec to text-based blueprint
- Changed P5 from file generation to code output
- Reduced notes from 150-200 words to 30-50 words per slide
- Simplified confidence to binary (Verified/Unverified)
- Reduced GT echo from 4 points to 2 points
- Removed drama threshold table
- Added continuation protocol for long outputs

---

## v1.0 (Original)

Initial pipeline with:
- P0: Client Intake
- P1: Research (internet research assumption)
- P2: Executive Summary
- P3: Slide Outline
- P4: Deck Specification (JSON)
- P5: Deck Production (file generation)

Known Issues:
- P1 assumed Claude could browse internet
- P4 JSON was too complex
- P5 file generation unreliable
- Output length expectations unrealistic
- No examples provided
