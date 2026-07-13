# QA evidence

Generated on 2026-07-13 against feature branch `feat/production-mvp`.

## Automated results

- `npm run validate`: passed, 10 HTML routes.
- `npm run test:static`: passed; 10 pages, nine catalog studies, SEO metadata, crawler-compatible 1200×630 PNG social card, locked disclosures, Netlify form tags, and all local links validated.
- `npm test`: passed from a clean shell with a self-contained ephemeral static server; 10 routes at 1440×900 and 390×844, one H1 per route, mobile navigation behavior, form controls, and zero browser console/page errors.
- `npm audit --audit-level=moderate`: 0 known vulnerabilities.
- Lighthouse (local production-equivalent static server): Performance 100, Accessibility 100, Best Practices 100, SEO 100.

## Visual review

- Desktop: no clipping, overlap, or broken alignment; catalog hierarchy and conversion surfaces are legible.
- Mobile 390px: no horizontal overflow; single-column object index is readable; CTA and menu controls meet the 44px target; no clipped content.
- Screenshots: `docs/screenshots/home-desktop.png` and `docs/screenshots/home-mobile.png`.

## Design slop diagnostic

Score: **0/10**. No tech gradient, generic indigo, feature-tile marketing grid, accent rails, glass blur, monument stats, icon toppers, indiscriminate centering, default Inter stack, or wrong-surface composition. The primary surface is deliberately **Explore**: a catalog index with browseable object studies.

## Production-only checks still required

CTO/Leonidas must verify Netlify form detection and one controlled delivery, CRM tags, production CSP/headers, apex and www HTTPS, analytics configuration, external uptime monitoring, rollback, and unchanged MX/TXT records after DNS cutover.
