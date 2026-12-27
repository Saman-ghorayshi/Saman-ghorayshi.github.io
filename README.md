# Saman Ghorayshi — Portfolio (`samsha.github.io`)

Editorial **Warm Obsidian & Burnished Brass** (`#0b0907` + `#d6a154`, archival-paper Light mode toggle) engineering portfolio showcasing production backend, distributed systems, applied AI, and Cloudflare Workers projects.

## Highlights

- **Bespoke Visual Identity:** Distinct warm-obsidian/brass aesthetic reserved exclusively for the portfolio (separate from each project's own unique UI).
- **Cinematic Scroll Story:** 4-scene bidirectional procedural Canvas filament narrative with strict `prefers-reduced-motion` support.
- **Interactive Engineering Labs:** Shaer-Fa 9B ablation explorer, CAS & D1 forensic labs, live SONAR telemetry widget, and filterable project ledger (`projects.json`).
- **Paper-Folds Project Dossiers:** Interactive perspective-hinged project architecture sheets that unfold cleanly without layout jumps (inspired by `batuhankarasakal/Skills` `paper-folds`).

## Files

| File | Purpose |
|---|---|
| `index.html` | Self-contained portfolio page (HTML/CSS/JS, Light & Dark modes) |
| `projects.json` | Structured project ledger metadata, verified test counts, and repo links |

## Local Preview & QA

```bash
python3 -m http.server 8080
# Open http://127.0.0.1:8080/
```

Visually audited in headless Chromium at `1440×900` (Dark & Light) and `390×844` mobile with `0` console/page errors and `0` horizontal overflow.
