# Deployment, DNS, monitoring, and rollback

## Netlify deployment

1. CTO reviews and merges the approved PR.
2. Import `hoyack/esoteric-supply` in Netlify; production branch `main`, publish directory `.`; no build command required.
3. Enable form detection and verify `drop-notices` appears.
4. Configure form notification/CRM routing outside the repository.
5. Add `esoteric.supply` and `www.esoteric.supply` custom domains; enable forced HTTPS.
6. Snapshot DNS before edits and preserve all MX/TXT/DKIM/DMARC records.
7. Update only web-host records needed for Netlify.

## Pre-cutover baseline (2026-07-12)

- Apex A: `23.227.38.65`
- MX: `mx00.ionos.com` and `mx01.ionos.com` (priority 10)
- TXT: `v=spf1 include:_spf-us.ionos.com ~all`
- Existing HTTPS probe fails local trust validation (`curl: (60)`); this must be replaced with valid production HTTPS.

## Verification

Check apex and www HTTPS, canonical, title, robots, sitemap, security headers, all routes, mobile/desktop Playwright suite, one controlled form submission, notification receipt, CRM tags, and that pre-cutover MX/TXT remain unchanged.

## Monitoring

Netlify deploy notifications plus an external five-minute HTTPS check on `/`. Alert on non-2xx/3xx, certificate expiry/failure, or title mismatch. Weekly form-routing spot check; monthly broken-link/source review.

## Rollback

Use Netlify's previous successful atomic deploy. If DNS cutover itself caused failure, restore the recorded previous web-host records only; never roll back or alter mail records. Re-run HTTPS, route, form, and DNS-mail verification after rollback.
