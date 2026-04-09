# Quantum Wallet Scorecard Studio

Standalone local MVP for ranking wallet archetypes by post-quantum recovery readiness.

## Live Demo

https://shipitandpray.github.io/quantum-wallet-scorecard/

## Why this exists

Most wallet comparisons talk about UX, brand, or hardware polish. This project isolates a narrower question that becomes more important in a post-quantum migration conversation: which wallet designs create the least recovery ambiguity when conditions get stressful?

## What it does

- Compares illustrative wallet profiles across six criteria:
- `backup clarity`
- `artifact portability`
- `script discipline`
- `drill support`
- `policy guardrails`
- `migration transparency`
- Ships with three weighting presets:
- `Retail Saver`
- `Multisig Desk`
- `Treasury Team`
- Lets you tune criteria weights live and reranks the leaderboard immediately
- Explains the selected wallet with dimension bars, strengths, and gaps
- Exports a badge-style SVG and copyable share text for the selected wallet

## How to use it

1. Pick a preset that matches your audience.
2. Adjust the criteria weights until the ranking reflects your view.
3. Click a wallet in the leaderboard to inspect its detailed breakdown.
4. Export the badge text or SVG for the current winner or talking point.

## Run it

From this directory:

```bash
python3 -m http.server 4280
```

Then open:

```text
http://localhost:4280
```

This project is also just a static `index.html`, so GitHub Pages can host it directly.

## Product direction

This works best as a shareable artifact, not a giant analytics app:

- public wallet scorecards
- review microsites
- comparison pages for newsletters and threads
- badge generators for ranked wallets

The core product is the scoring engine plus the exported badge, not the sample data.

## Tech

- Single-file static app
- No build step
- No backend
- Browser-only local state

## Notes

- The built-in wallets are illustrative product archetypes, not live vendor audits.
- This project is best thought of as a scorecard engine and badge generator.
- If you want to publish a real market ranking, replace the sample profiles with audited wallet research first.
