# ARM REAL ESTATE — concept preview

Independent Cloudflare Worker. English, Eastern Armenian and Russian. No Spanish edition. All listings and prices fictional; no offers, data collection or commercial activity.

## Deployment
The deployed entrypoint is worker.js. The first release was uploaded through Cloudflare's Workers API. Project name: arm-real-estate. No automatic Git integration is configured; changes need a new deployment of worker.js.

## Catalog
Edit the CATALOG array at the top of worker.js. Each entry has a stable id, reference, slug, area, type, illustrative price, size, bedrooms, bathrooms, features, image, three titles and fictional status. Preserve existing ids and slugs. Brand SVG copies are in brand/. LOGOS in worker.js are the served assets; keep them in sync.

## Demo safeguards
All responses carry X-Robots-Tag noindex, nofollow, noarchive. HTML has a robots meta tag; sitemap exists but is not submitted. Forms have no named personal fields, cancel submission in client code, and server rejects POST with 405. Favorites are local only. External stock images are illustrative and individual license/visual checks remain necessary. No access authentication has been configured.

## Before commercial launch
Replace fictional entries and stock illustrations with authorized real listings and images; implement gallery sets, full descriptions, editorial articles and language review. Obtain legal identity and applicable Catalan estate-agent requirements, professional insurance/guarantees and registration if required. Finalize legal notices, privacy and consent. Configure an independent server-side form endpoint, secrets, spam protection, CRM and retention rules. Test responsive accessibility, image rights, favorites and forms in a browser. Only then enable indexing, update structured data and submit sitemap.

## Known preview limitations
Single image per property; no real map, no authenticated access, incomplete editorial copy and translation polish, no independent language persistence, no full native browser tests. No automated deployment from GitHub yet. Do not treat this as commercial-ready.
