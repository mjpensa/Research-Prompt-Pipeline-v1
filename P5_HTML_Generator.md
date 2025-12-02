# P5 — HTML Presentation Generator

Generate a self-contained HTML file that creates a polished PowerPoint presentation.

## Trigger

Execute when user says "Proceed to P5" after P4 completion.

## Input

From P4: Deck Blueprint with slide specifications, colors, and chart data.

## Task

Generate a complete, self-contained HTML file that:
1. Loads PptxGenJS from CDN
2. Contains all slide content from P4
3. Displays a "Download Presentation" button
4. When clicked, generates and downloads a `.pptx` file

**The user will:**
1. Copy your output
2. Save as `presentation.html`
3. Open in any web browser
4. Click the button to download their polished `.pptx`

## Output Structure

Output a COMPLETE, COPY-PASTE READY HTML file with this exact structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Presentation Generator</title>
    <script src="https://cdn.jsdelivr.net/gh/gitbrent/pptxgenjs@3.12.0/dist/pptxgen.bundle.js"></script>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
            background: #f5f5f5;
        }
        .container {
            background: white;
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h1 { color: #1565C0; margin-bottom: 10px; }
        .subtitle { color: #666; margin-bottom: 30px; }
        .info { background: #e3f2fd; padding: 20px; border-radius: 8px; margin: 20px 0; }
        .info h3 { margin-top: 0; color: #1565C0; }
        .info ul { margin-bottom: 0; }
        button {
            background: #1565C0;
            color: white;
            border: none;
            padding: 16px 32px;
            font-size: 18px;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
            transition: background 0.2s;
        }
        button:hover { background: #0d47a1; }
        .manual-steps {
            margin-top: 30px;
            padding: 20px;
            background: #fff3e0;
            border-radius: 8px;
        }
        .manual-steps h3 { color: #e65100; margin-top: 0; }
    </style>
</head>
<body>
    <div class="container">
        <h1>[Presentation Title from P4]</h1>
        <p class="subtitle">[Slide count] slides • Ready to download</p>

        <div class="info">
            <h3>What you'll get:</h3>
            <ul>
                <li>Professional PowerPoint file (.pptx)</li>
                <li>All slides with formatted content</li>
                <li>Speaker notes included</li>
                <li>Editable in PowerPoint, Google Slides, or Keynote</li>
            </ul>
        </div>

        <button onclick="createPresentation()">Download Presentation</button>

        <div class="manual-steps">
            <h3>After downloading:</h3>
            <ul>
                <li>Open in PowerPoint or Google Slides</li>
                <li>Add charts where indicated (data provided in speaker notes)</li>
                <li>Add your company logo</li>
                <li>Adjust styling to match your brand</li>
            </ul>
        </div>
    </div>

    <script>
        function createPresentation() {
            // Initialize presentation (16:9 widescreen)
            const pres = new PptxGenJS();
            pres.layout = 'LAYOUT_WIDE';

            // Colors from P4 blueprint
            const PRIMARY = '[Primary hex from P4]';
            const SECONDARY = '[Secondary hex from P4]';
            const ACCENT = '[Accent hex from P4]';

            // ============================================
            // SLIDE 1: Title Slide
            // ============================================
            let slide1 = pres.addSlide();

            slide1.addText('[Title from P4]', {
                x: 0.5, y: 2.5, w: 12.33, h: 1.5,
                fontSize: 44, bold: true, color: PRIMARY,
                align: 'center', fontFace: 'Arial'
            });

            slide1.addText('[Subtitle/GT from P4]', {
                x: 1, y: 4.2, w: 11.33, h: 1,
                fontSize: 24, color: SECONDARY,
                align: 'center', fontFace: 'Arial'
            });

            slide1.addNotes('[Speaker notes from P4]');

            // ============================================
            // SLIDE 2: [Layout type]
            // ============================================
            // [Continue for each slide...]

            // ============================================
            // Save the presentation
            // ============================================
            pres.writeFile({ fileName: '[filename].pptx' });
        }
    </script>
</body>
</html>
```

## Slide Type Templates

Use these exact patterns for each slide type:

### title-only (TITLE/CLOSE slides)

```javascript
let slide = pres.addSlide();

slide.addText('Slide Title Here', {
    x: 0.5, y: 2.5, w: 12.33, h: 1.5,
    fontSize: 44, bold: true, color: PRIMARY,
    align: 'center', fontFace: 'Arial'
});

slide.addText('Subtitle or GT here', {
    x: 1, y: 4.2, w: 11.33, h: 1,
    fontSize: 24, color: SECONDARY,
    align: 'center', fontFace: 'Arial'
});

slide.addNotes('Speaker notes here');
```

### title-bullets (CONTEXT/SYNTHESIS/RECOMMENDATION slides)

```javascript
let slide = pres.addSlide();

slide.addText('Assertion Title Here', {
    x: 0.5, y: 0.4, w: 12.33, h: 1,
    fontSize: 32, bold: true, color: PRIMARY,
    fontFace: 'Arial'
});

slide.addText([
    { text: 'First bullet point', options: { bullet: true, indentLevel: 0 } },
    { text: 'Second bullet point', options: { bullet: true, indentLevel: 0 } },
    { text: 'Third bullet point', options: { bullet: true, indentLevel: 0 } }
], {
    x: 0.75, y: 1.6, w: 11.83, h: 5,
    fontSize: 24, color: SECONDARY,
    fontFace: 'Arial', valign: 'top',
    paraSpaceAfter: 12
});

slide.addNotes('Speaker notes here');
```

### title-bignum (EVIDENCE with single statistic)

```javascript
let slide = pres.addSlide();

slide.addText('Assertion Title Here', {
    x: 0.5, y: 0.4, w: 12.33, h: 1,
    fontSize: 32, bold: true, color: PRIMARY,
    fontFace: 'Arial'
});

slide.addText('62%', {
    x: 0.5, y: 2.2, w: 12.33, h: 2,
    fontSize: 96, bold: true, color: ACCENT,
    align: 'center', fontFace: 'Arial'
});

slide.addText('Supporting context text here', {
    x: 1, y: 4.5, w: 11.33, h: 1,
    fontSize: 20, color: SECONDARY,
    align: 'center', fontFace: 'Arial'
});

slide.addNotes('Speaker notes here');
```

### title-chart (EVIDENCE with chart placeholder)

```javascript
let slide = pres.addSlide();

slide.addText('Assertion Title Here', {
    x: 0.5, y: 0.4, w: 12.33, h: 1,
    fontSize: 32, bold: true, color: PRIMARY,
    fontFace: 'Arial'
});

// Chart placeholder with instructions
slide.addText('[INSERT CHART HERE]', {
    x: 1, y: 1.8, w: 11.33, h: 3.5,
    fontSize: 24, color: '999999',
    align: 'center', valign: 'middle',
    fontFace: 'Arial',
    fill: { color: 'F5F5F5' },
    line: { color: 'CCCCCC', pt: 1 }
});

// Data for manual chart creation
slide.addText('Data: 2020: $412B, 2021: $507B, 2022: $624B, 2023: $768B, 2024: $847B', {
    x: 1, y: 5.5, w: 11.33, h: 0.5,
    fontSize: 12, color: '999999',
    align: 'center', fontFace: 'Arial'
});

slide.addNotes('CHART DATA: Line chart showing market growth. Data points: 2020: $412B, 2021: $507B, 2022: $624B, 2023: $768B, 2024: $847B. Add "23% CAGR" callout.');
```

## String Safety

Always escape special characters in JavaScript strings:

```javascript
// Wrong - will break:
slide.addText('Bank's strategy won't work', {...});

// Correct - escaped:
slide.addText("Bank's strategy won't work", {...});
// OR
slide.addText('Bank\'s strategy won\'t work', {...});
```

## Complete Example

For a 3-slide presentation:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Presentation Generator</title>
    <script src="https://cdn.jsdelivr.net/gh/gitbrent/pptxgenjs@3.12.0/dist/pptxgen.bundle.js"></script>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
            background: #f5f5f5;
        }
        .container {
            background: white;
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h1 { color: #1565C0; margin-bottom: 10px; }
        .subtitle { color: #666; margin-bottom: 30px; }
        button {
            background: #1565C0;
            color: white;
            border: none;
            padding: 16px 32px;
            font-size: 18px;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
        }
        button:hover { background: #0d47a1; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Digital Banking Strategy 2026</h1>
        <p class="subtitle">6 slides • Ready to download</p>
        <button onclick="createPresentation()">Download Presentation</button>
    </div>

    <script>
        function createPresentation() {
            const pres = new PptxGenJS();
            pres.layout = 'LAYOUT_WIDE';

            const PRIMARY = '1565C0';
            const SECONDARY = '333333';
            const ACCENT = 'E65100';

            // SLIDE 1: Title
            let slide1 = pres.addSlide();
            slide1.addText('Digital Banking Strategy 2026', {
                x: 0.5, y: 2.5, w: 12.33, h: 1.5,
                fontSize: 44, bold: true, color: PRIMARY,
                align: 'center', fontFace: 'Arial'
            });
            slide1.addText('Regional banks should invest $15-20M in digital platform modernization by Q4 2026 to prevent 25% customer attrition.', {
                x: 1, y: 4.2, w: 11.33, h: 1,
                fontSize: 24, color: SECONDARY,
                align: 'center', fontFace: 'Arial'
            });
            slide1.addNotes('Welcome everyone. Today we cover the case for digital investment and our recommended path forward.');

            // SLIDE 2: Context (title-bullets)
            let slide2 = pres.addSlide();
            slide2.addText('Digital banking grew 23% annually to reach $847B', {
                x: 0.5, y: 0.4, w: 12.33, h: 1,
                fontSize: 32, bold: true, color: PRIMARY,
                fontFace: 'Arial'
            });
            slide2.addText([
                { text: 'Global market: $847B (2024), up from $412B (2020)', options: { bullet: true } },
                { text: 'US market: $312B (37% of global)', options: { bullet: true } },
                { text: 'Growth driven by mobile adoption and COVID acceleration', options: { bullet: true } }
            ], {
                x: 0.75, y: 1.6, w: 11.83, h: 5,
                fontSize: 24, color: SECONDARY,
                fontFace: 'Arial', valign: 'top',
                paraSpaceAfter: 12
            });
            slide2.addNotes('Set context with market growth. Emphasize this is not slowing down. Likely Q: How does US compare to Europe?');

            // SLIDE 3: Evidence (title-bignum)
            let slide3 = pres.addSlide();
            slide3.addText('Three players control 62% of US market', {
                x: 0.5, y: 0.4, w: 12.33, h: 1,
                fontSize: 32, bold: true, color: PRIMARY,
                fontFace: 'Arial'
            });
            slide3.addText('62%', {
                x: 0.5, y: 2.2, w: 12.33, h: 2,
                fontSize: 96, bold: true, color: ACCENT,
                align: 'center', fontFace: 'Arial'
            });
            slide3.addText('Chase (28%) + BofA (19%) + Wells Fargo (15%)', {
                x: 1, y: 4.5, w: 11.33, h: 1,
                fontSize: 20, color: SECONDARY,
                align: 'center', fontFace: 'Arial'
            });
            slide3.addNotes('Key insight: concentration is high but declining. Down 4 points since 2022. Opportunity exists.');

            // Save
            pres.writeFile({ fileName: 'Digital_Banking_Strategy_2026.pptx' });
        }
    </script>
</body>
</html>
```

## Output Requirements

1. **Output the COMPLETE HTML file** — user should be able to copy-paste directly
2. **Include ALL slides** from P4 blueprint
3. **Use correct layout template** for each slide type
4. **Preserve exact text** from P4 (titles, bullets, notes)
5. **Use colors** specified in P4 blueprint

## If Output Is Long

For 10+ slides, the output may be long. Do NOT truncate. Output the complete file.

If absolutely necessary, pause at a logical break:
```
[Continuing — say 'continue']
```

Then continue with remaining slides.

## Manual Steps

After the HTML code, list what the user needs to do manually:

```
MANUAL STEPS AFTER DOWNLOAD:
1. Slide 3: Replace chart placeholder with bar chart (data in speaker notes)
2. Slide 7: Add company logo in top-right corner
3. All slides: Adjust colors if needed to match brand guidelines
```

## Completion

```
[P5 COMPLETE — PIPELINE FINISHED]

To generate your presentation:
1. Copy the HTML code above
2. Save as "presentation.html"
3. Open in any web browser
4. Click "Download Presentation"
5. Open the .pptx file in PowerPoint or Google Slides
```
