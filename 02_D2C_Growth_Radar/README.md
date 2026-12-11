# D2C Growth Radar — Volopay Growth Prospecting

A static, browser-based prospecting dashboard for researching, scoring, and drafting signal-led outreach for Indian D2C brands.

## What It Does
D2C Growth Radar helps Volopay's growth team identify high-potential Indian consumer brands, verify expansion signals and finance decision-makers without hallucination, score accounts out of 100 points, and generate tailored multi-channel outreach.

## Main Features
- **Prospecting Radar**: Filterable, searchable, and sortable table of 14 Indian D2C brands with live KPI cards.
- **Prospect Detail Drawer**: Slide-over panel showing company overview, growth signal evidence, source links, LinkedIn verification links, editable pipeline status, and a 4-touch outreach sequence (LinkedIn connection note, DM, cold email, 5-day follow-up) plus the Tally/bank cards objection response.
- **Scoring Methodology**: Transparent 100-point rubric excluding unverified and historical (2024) signals, and awarding `+10` contact points only for verified finance decision-makers with auditable role evidence.
- **Research Workflow & AI Prompts**: 9-step prospecting playbook, AI hallucination case study, and copyable prompts.
- **Add New Prospect & CSV Export**: Add custom prospects with strict verification checks, persist edits in `localStorage`, export filtered views to CSV, or reset to defaults.

## How to Run Locally
1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox), **or** serve the folder locally:
   ```powershell
   npx serve .
   ```
   Then open the local URL shown in the terminal.

## Dependencies & Requirements
- **External CDNs** (loaded via HTTPS in `index.html`, internet connection required):
  - Tailwind CSS (`https://cdn.tailwindcss.com`)
  - Lucide Icons (`https://unpkg.com/lucide@latest`)
  - Google Fonts — Inter (`https://fonts.googleapis.com`)
- **Browser Storage**: Edits, pipeline statuses, and added prospects are stored in browser-specific `localStorage` (`volopay_d2c_growth_radar_v2`). Use **Export CSV** for a portable backup.
