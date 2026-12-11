# AI-Assisted Research Workflow & Prompts

This document captures the 9-step prospecting workflow and the three reusable AI prompts embedded in the **Research Workflow & AI Prompts** tab of `index.html`.

## 9-Step Prospecting Workflow
1. **Identify Target D2C Brand**: Source emerging Indian consumer brands from Inc42 Fast42 lists, quick-commerce bestseller shelves, and VC portfolios.
2. **Find Recent Growth Signal**: Look for concrete operational inflection points: Series A/B funding, 10+ offline stores, or Blinkit/Zepto launches.
3. **Verify Primary Source**: Attach a direct link from Economic Times, Inc42, Entrackr, YourStory, Mint, or official company press releases.
4. **Identify Finance Buyer**: Map the relevant economic buyer: CFO/VP Finance for Series B+ brands; Founder/COO for Seed/Series A teams.
5. **Verify Current Role**: Cross-check LinkedIn profiles to confirm tenure. If unconfirmed, flag as `"Needs verification"` rather than guessing.
6. **Hypothesize Volopay Fit**: Translate the growth signal into a qualification question (e.g., store-level cards vs. vendor invoice approvals).
7. **Score the Prospect**: Apply the 100-point transparent rubric so SDRs spend effort on High-Priority (≥45 pt) accounts.
8. **Draft Signal-Led Outreach**: Write concise, non-salesy messages referencing the exact signal without presuming internal finance pain.
9. **Track & Export Pipeline**: Update outreach status in real time and export clean CSV batches into CRM/sequencing tools.

## Reusable AI Prompts

### Prompt 1: Signal Extraction & Source Grounding
```text
Act as a B2B fintech research analyst for Volopay. Research the Indian D2C brand [COMPANY_NAME] ([WEBSITE]).
Find ONLY verifiable growth signals from the last 18 months (funding rounds, offline store openings, quick-commerce launches on Blinkit/Zepto/Instamart, or major category expansions).
Rules:
1. Cite a credible publication (Economic Times, Inc42, Entrackr, YourStory, Mint, or official press release).
2. If no verifiable public signal exists, output "Needs verification" — do NOT guess funding amounts or store counts.
3. Explain in 2 sentences why this operational expansion could create multi-channel spend, vendor payout, or approval complexity for a finance team.
```

### Prompt 2: Decision-Maker Verification & Persona Mapping
```text
Identify the current finance or operations decision-maker at [COMPANY_NAME] (target roles: CFO, VP Finance, Finance Head, Finance Controller, COO, or Founder).
Strict Guardrails:
- Never invent names, LinkedIn URLs, or email addresses.
- If a name and title are found in public news or LinkedIn snippets, mark status as "Needs verification" unless confirmed current, and provide a LinkedIn search query link instead of a guessed URL.
- If no individual is publicly verifiable, return "Not verified" and recommend the single best buyer persona based on the company's stage.
```

### Prompt 3: Non-Promotional Signal-Led Outreach
```text
Write a 4-touch outbound sequence (LinkedIn connection note under 280 chars, LinkedIn DM, Cold Email under 90 words, and 5-day follow-up) from a Volopay growth specialist to [DECISION_MAKER] ([TITLE]) at [COMPANY_NAME].
Context: [VERIFIED_GROWTH_SIGNAL].
Tone & Constraints:
- Natural, peer-to-peer, concise, and specific to their expansion.
- NEVER assume they have a broken finance process; frame spend visibility, corporate cards, and vendor approvals as a question to explore.
- Avoid buzzwords ("synergy", "revolutionary", "game-changer", "hope this finds you well").
```
