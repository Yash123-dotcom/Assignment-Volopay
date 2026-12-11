# D2C Growth Radar — Volopay Growth Prospecting

A static, browser-based prospecting dashboard for researching, scoring, and drafting signal-led outreach for Indian D2C brands.

## Files
- `index.html` — Main deployable static dashboard (copied from `d2c_growth_radar_volopay_growth_prospecting_dashboard.html`).
- `d2c_growth_radar_volopay_growth_prospecting_dashboard.html` — Source HTML file.

## Running Locally
Open `index.html` directly in any modern browser, or serve the folder locally:
```powershell
npx serve .
```

## External CDN Dependencies
`index.html` loads the following third-party assets over HTTPS:
- **Tailwind CSS**: `https://cdn.tailwindcss.com`
- **Lucide Icons**: `https://unpkg.com/lucide@latest`
- **Google Fonts (Inter)**: `https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap`

An active internet connection is required for styling and icons to render.

## Data Persistence & Browser Storage
- Prospect edits, pipeline statuses, and newly added prospects are stored in **browser-specific `localStorage`**.
- Data does not sync across different browsers, devices, or incognito sessions.
- Use **Export CSV** to save a portable backup, or **Reset Data** to restore the default 14 researched prospects.

## Scoring & Verification Rules
- **Signals**: Recent Funding (`+25`), Multiple New Stores (`+20`), Quick-Commerce Expansion (`+15`), International Expansion (`+15`), New Product Categories (`+10`), Significant Hiring (`+10`). Historical (2024) and unverified signals receive `0` points.
- **Finance Decision-Maker (`+10`)**: Awarded only when all of the following are true: `verificationStatus === 'Verified'`, non-empty decision-maker name, direct LinkedIn `/in/` profile URL, `linkedinVerified === true`, an approved finance title (`CFO`, `Chief Financial Officer`, `Finance Head`, `Head of Finance`, `VP Finance`, `Finance Controller`, `Director of Finance`), and auditable current-role evidence (`roleEvidenceNote` + valid `roleEvidenceUrl`). Verified non-finance contacts (such as Founders/CEOs) and contacts with incomplete evidence receive `0` finance-buyer points.
- **Priority Tiers**: High (`45–100`), Medium (`25–44`), Research (`0–24`). Maximum score is capped at `100`.
