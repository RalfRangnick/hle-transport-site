# HLE Marine transport site: rules for the AI maintaining this repo

Site: https://transport.hlemarine.sg/ (static HTML, hosted on Cloudflare Pages, deploys from `main`).
Purpose: rank when ship agents, ship owners and ship management companies search for crew change / seafarer transport in Singapore, including PSA terminals (Tuas, Pasir Panjang, Tanjong Pagar, Keppel, Brani). HLE Marine is NOT a ship agent and does not offer husbandry.

## Facts you may use (confirmed by the owner)
- Legal name HLE PTE. LTD.; brand HLE Marine; serving seafarers in Singapore since 2003; member of the Singapore Shipping Association (SSA)
- 10 Kaki Bukit Ave 4, #07-72 Premier@Kaki Bukit, Singapore 415874
- Phone / WhatsApp +65 8447 9283; email enquiries@hlemarine.sg (changed from enquiries@huilongenterprise.sg by the owner, Dec 2026)
- Main site https://www.hlemarine.sg/ (Wix); LinkedIn https://www.linkedin.com/company/hlemarine
- Never invent ratings, reviews, certifications, prices, fleet sizes, sustainability numbers or client names. If unsure, leave it out and ask.

## Credentials (confirmed by the owner, Dec 2026)
- Authorised Crew Change Transport Pass Holder for PSA (confirm exact official wording and issuing body before using it anywhere new)
- Supporting Sponsor (Transport), Singapore Maritime Week
- Member, Singapore Shipping Association (SSA)
- Footer line: "HLE Marine Transport. Part of HLE Marine's services."
- Header menu is a single "Request a quote" button while the site is one page. Add navigation only when there are more pages.

## Brand assets
- Logos and share image are in /images (hle-logo.webp, ssa-logo.webp, og-image.jpg). Use only these; do not recreate or alter the logos. Third-party logos (PSA, SSA, Singapore Maritime Week) must stay unaltered.
- hero-crew-van.webp and port-crew-van.webp look like AI-generated illustrations: never caption them as HLE's own vehicles, staff or operations. Replace with real photos when available.
- Do not publish images showing identifiable people, passenger names or other companies' branding without the owner's confirmation.

## Checklist before every commit
1. Every page: exactly one H1, unique <title> (under ~60 chars), unique meta description (under ~160), canonical URL on transport.hlemarine.sg, lang="en-SG".
2. JSON-LD parses as valid JSON and matches visible page text (FAQ answers in schema must equal the FAQ on the page).
3. All images have descriptive alt text and are WebP/compressed, with width and height set.
4. Every new page is added to sitemap.xml (with lastmod) and linked from the home page or nav.
5. No broken internal links; external links to hlemarine.sg are intentional.
6. Keep pages server-rendered plain HTML; no content that needs JavaScript to appear.
7. Do not add 404 or thank-you pages to the sitemap.

## Planned pages (add as content is confirmed)
/crew-change-psa-terminals/, /airport-seafarer-transfers/, /faq/, /contact/, and one page per terminal if there is enough real content.

## Pages added Dec 2026
- /services/ (content restated in our own words from hlemarine.sg/marine-transport), /resources/, /careers/. Videos: YouTube eBH2nviouvs (OMS tutorial) and zHoEV3yliRo (OMS mobile app walkthrough), loaded on click via youtube-nocookie.
- Do not add VideoObject schema without the real upload dates. Do not describe carbon figures as certified. Say "since 2003", not "17 years".
