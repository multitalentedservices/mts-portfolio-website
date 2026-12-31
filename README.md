# MTS Portfolio Website

**Portfolio Build Queue #1 — Multi-Talented Services (MTS)** · REBUILT 2026-11-21 (the pre-pipeline v1 was rejected by the owner and replaced from scratch)

MTS's own flagship portfolio site — MTS Core design system (black / white / lime #A4D65E, typography-first, dark). Five pages: Home, Work (the 13-demo portfolio queue), Services, About, Contact.

- Hand-coded HTML/CSS/vanilla JS; no build step; Google Fonts is the only third-party request.
- Integrations (lead form → Google Sheet, WhatsApp tracking, GA4, Meta Pixel) are **pre-wired local stubs with demo placeholder IDs** — nothing transmits data. See `BUILD-NOTES.md`.
- This asset is a **DEMO** and is labelled DEMO in the footer of every page.
- Tests: `node tests.js` (270 checks) · QA evidence: `screenshots/` · Verdict: `Scorecard-Verdict.md`.
- Repo status: code pushed via connector; images are uploaded separately (connector is text-only) — see the delivery record before calling the repo complete.
