# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A client-side **agricultural water management / irrigation project evaluation tool** with multi-language support (Japanese, French). Users score 7 evaluation domains (each with 5 sub-items rated 0–5) and export results as JSON, CSV, or PDF. The `data/sample-data.json` contains a separate generic HR evaluation schema and does **not** correspond to the HTML evaluation files.

## Development Commands

```bash
# Start development server
npm start              # python -m http.server 8000
npm run serve          # npx http-server -p 8000 -o
npm run preview        # open versions/v21/index.html directly
```

## File Structure

```
evaluation-system/
├── versions/v21/index.html          # Japanese version (農業・水利事業評価ツール, v21)
├── languages/
│   ├── japanese/index.html          # Japanese version (日本語版)
│   └── french/index.html            # French version
├── data/
│   ├── sample-data.json             # Standalone HR evaluation schema (not used by HTML files)
│   └── templates/                   # Empty
├── others/                          # Source reference documents (Numbers, CSV, PDF criteria files)
└── docs/README.md                   # Extended documentation
```

## Architecture

All three HTML files are self-contained single-page applications with identical structure — embedded CSS and JavaScript, no module system. CDN dependencies: Chart.js 3.9.1, html2canvas 1.4.1, jsPDF 2.5.1.

### JavaScript State & Functions (all three HTML files share this pattern)

Global `evaluationData` object holds all state:
```javascript
{
  title, author, datetime, comment,
  items: [{ name, subItems: [{ name, score }], average }]
}
```

Key functions:
- `init()` — sets datetime, renders items, wires event listeners, draws chart
- `renderEvaluationItem(itemIndex)` / `rerenderEvaluationItem(itemIndex)` — DOM creation for each domain
- `updateScore(itemIndex, subIndex, score)` — updates score, recalculates, rerenders, redraws chart
- `calculateAverage(itemIndex)` — sums sub-item scores (stored as raw sum, not divided)
- `updateChart()` — destroys and recreates Chart.js radar chart (max axis: 25)
- `downloadJSON()` / `downloadCSV()` / `downloadPDF()` — export functions
- `loadJSON(event)` — restores state from uploaded JSON file

### Scoring System

Each of the 7 domains has 5 sub-items scored **0–5**. `item.average` stores the **sum** (0–25), not a mean. The radar chart's max scale is 25.

### PDF Export Limitation

jsPDF uses Helvetica, which does not support Japanese or French accented characters. Any non-ASCII character in the exported PDF is replaced with `***`. This is a known, accepted limitation.

## Evaluation Domains (v21 / Japanese)

1. 水資源・水利システム分野 — Water resources & irrigation system
2. 技術・工学分野 — Technical & engineering
3. 経済・財務分野 — Economic & financial
4. 社会・コミュニティ分野 — Social & community
5. 環境・生態系分野 — Environment & ecosystem
6. 制度・ガバナンス分野 — Institutional & governance
7. 運営・維持管理分野 — Operations & maintenance

## Development Guidelines

- Each HTML file is fully self-contained. When adding features, update all language versions consistently.
- The CDN dependencies (Chart.js, html2canvas, jsPDF) are loaded remotely — do not assume offline access.
- `others/` contains read-only reference documents; do not modify them.
- There are no automated tests or linting tools.
