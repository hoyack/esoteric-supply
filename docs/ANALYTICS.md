# Analytics contract

Plausible is preferred after CTO supplies the production domain configuration. No analytics secret belongs in the repository.

## Events

- `hero_catalog`: homepage catalog entry click
- `hero_notify`, `header_notify`, `footer_notify`: drop-notice CTA positions
- `drop_waitlist`: notify form submit button
- Future `affiliate_click`: must include `object_slug` and `partner`, never personal data
- Future `sponsor_inquiry`: collaboration inquiry

## Weekly scorecard

Unique visitors, route views, CTA clicks, completed drop notices, conversion rate, source/UTM, affiliate outbound clicks (when active), qualified maker/sponsor conversations, and corrections. Never place names, email addresses, or free-form submission text in analytics events.
