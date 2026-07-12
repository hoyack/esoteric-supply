# Esoteric Supply

Production-ready static MVP for [esoteric.supply](https://esoteric.supply): an editorial catalog for symbolic art, ritual craft, and unusual design—without medical or spiritual guarantees.

## Local development

```bash
npm ci
npm run serve
# in another shell
npm run validate
npm run test:static
npm test
```

## Public routes

- `/` editorial catalog homepage
- `/catalog/` nine object studies and catalog standard
- `/journal/` launch field notes
- `/about/` editorial charter and business model
- `/notify/` spam-protected Netlify drop-notice form
- `/privacy/`, `/terms/`, `/disclosure/`, `/corrections/`

## Architecture

Dependency-light static HTML/CSS/JS, hosted on Netlify. Forms use Netlify Forms with a honeypot. No active affiliate links, inventory, checkout, user accounts, or secrets are included. See `docs/` for the concept, revenue model, analytics, content loop, deployment, monitoring, and rollback handoff.

## Governance

- Feature branches and pull requests only; CTO owns merge and production cutover.
- CMO acceptance is required before merge.
- `© 2026 Hoyack. All rights reserved.` is the required footer.
- No medical claims, spiritual guarantees, fear marketing, fake proof, or unmarked commercial relationships.
