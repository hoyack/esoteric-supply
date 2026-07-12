# Architecture and security

Static HTML, CSS, SVG, and small progressive-enhancement JavaScript deploy from the repository root to Netlify. There is no runtime application server, database, account system, checkout, or active inventory.

The drop-notice form uses Netlify Forms, a hidden `form-name`, a honeypot, explicit consent, and minimal fields. Netlify platform abuse controls provide the hosting-level rate/abuse gate; production form notifications and CRM synchronization require CTO/Phenex configuration outside the public repo.

`netlify.toml` sets a restrictive CSP, frame denial, MIME sniff protection, strict referrer behavior, restricted browser permissions, and immutable asset caching. The site has no third-party scripts by default.
