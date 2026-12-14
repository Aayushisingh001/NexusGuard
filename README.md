# NexusGuard — Investigation Studio
[![Engine tests](https://github.com/Aayushisingh001/NexusGuard/actions/workflows/test.yml/badge.svg)](https://github.com/Aayushisingh001/NexusGuard/actions/workflows/test.yml)
[![Version](https://img.shields.io/badge/version-v1.0.0-blue)](https://github.com/Aayushisingh001/NexusGuard/releases/tag/v1.0.0)
![Release](https://img.shields.io/badge/release-preview-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow)
![Privacy](https://img.shields.io/badge/privacy-local--first-teal)
![Platform](https://img.shields.io/badge/platform-PWA-blue)

**[Launch NexusGuard →](https://aayushisingh001.github.io/NexusGuard/)**


Local-first security event analysis and explainable incident correlation. A browser-based SOC learning and investigation prototype, not a production SIEM.

## Features
- JSONL import, synthetic training case, searchable event explorer and distribution chart.
- Five-minute authentication correlation, evidence IDs, heuristic scores and defensive guidance.
- SHA-256 fingerprint of original imported bytes and JSON report excluding source/user fields and raw messages (review remaining labels and timestamps before sharing).
- Offline application shell after first successful online load. No backend, accounts, dependencies or telemetry.

## Run
Use a static HTTP server (e.g. `python -m http.server 8000`), then open localhost:8000. For GitHub Pages, publish main branch root. HTTPS or localhost is required for Web Crypto and service workers. Run `node --test tests/*.test.mjs` with Node 22.

## Input
One JSON object per line: `{"time":"2026-01-01T10:00:00Z","source":"192.0.2.10","user":"demo","action":"login_failed"}`. Supported correlation actions: login_failed and login_success. Maximum 5 MB / 20,000 events. Invalid lines are retained as unparsed. Only first 250 filtered events and 100 findings displayed; report includes all findings.

## Architecture and interview notes
Parser normalises records; Map groups by source/user; per-group sorting is O(n log n) worst case; sliding window advances a head pointer in O(n), excluding evidence list output cost. Evidence lists can increase output size. DOM textContent prevents imported text being interpreted as HTML. SHA-256 identifies bytes, not provenance or authenticity. Rule scores are not probabilities; MITRE labels are possible associations, not confirmed techniques. Session data is memory-only; clearing the session is not secure memory erasure. Offline cache contains app assets, not imported logs. No live monitoring, ML, PDF export, encrypted vault, network graph or arbitrary log formats in this release.

## Security and privacy
Use only logs you are authorised to inspect. Avoid importing secrets on shared devices. No independent security audit. Report labels and timestamps may still be sensitive. See SECURITY.md.

## Portfolio description (after deployment and verification)
Developed a local-first security investigation prototype featuring time-window event correlation, explainable risk scoring, SHA-256 evidence fingerprints, and offline-capable browser architecture with automated engine tests.
