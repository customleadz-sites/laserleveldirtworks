# Laser Level Dirtworks — Google Ads landing pages

Pages: `/` (Demolition), `/excavation`, `/dirt-work`, `/land-clearing` — deployed from this repo root to laserleveldirtworks.vercel.app (customleadz-sites/laserleveldirtworks).

- **Ad ↔ page alignment:** aligned 2026-09-02 to the live ads in campaign `NEW | Leads | search`. Map + history: `google-ads/campaigns/ad-page-alignment.md`. If the ads change, re-run the alignment pass (text only).
- **Forms:** Web3Forms (key in each page's hidden input; leads → Laserleveldirtworks@gmail.com), fires Google Ads conversion `Quote Form Submit`. Free plan = browser-only; curl tests always fail — test in a browser.
- **Tracking:** gtag AW-11509853415 + website-call phone snippet on every page.
- **Images/video:** serve the `.webp` files; originals (`.png/.jpg/.mov`) stay in `assets/` — never delete renamed assets. Hero video = `assets/hero-demolition.mp4` (+ poster). `vercel.json` sets immutable caching on assets.
- **Hours on the pages:** Mon–Fri 7–7 matches the ad schedule; Saturday reads "We answer calls" because Ivan takes Saturday calls even though the ads are off that day (Kennedy, 2026-11-30). If the weekday schedule changes, change both.
- **Quality block + form field (2026-11-30):** every page has a "What's in the Job" section (`.quality`, before Why Us) and a "Project Type & Size" form field (`project_size`). Claims in the block all come from copy already on the pages.
- Changes log for the ad account: `google-ads/reports/2026-11-30-changes.md (latest)`.
