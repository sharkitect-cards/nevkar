# NevkaR — Digital Business Card + Customer App

**Noé's card (his own home screen, "My Card"):** https://cards.sharkitectdigital.com/nevkar/
**Customer app (NFC chip + every QR):** https://cards.sharkitectdigital.com/nevkar/v/
**Contact file (Save to my contacts):** https://cards.sharkitectdigital.com/nevkar/contact.vcf

Program the physical NFC card and every QR with the **`/v/` app URL** (CEO ruling 2026-12-19, brain
`8b79500d`: an exception to the card standard's "chip + QR = contact.vcf", for NevkaR only). The app page
keeps a **Save to my contacts** button that opens the contact file.

## What the customer app does

- Call or text Noé in one tap.
- **Request a tow:** urgency (right now / later today / pick a day), one-tap GPS location (the exact pin goes
  to Noé with the address), what happened, drop-off, vehicle, name and phone. It posts to the same n8n
  intake as the website tow form ("NevkaR - Website Forms Intake", `neuqQhLwuF3XJjqN`): Airtable row,
  Slack to #alerts and to Noé, automated call to Noé. The alert says it came from the card app and shows
  the urgency and a tap-to-open map pin.
- **Saturday (Kansas City time) and Kansas** go to Midtown Service through the website's hand-off endpoint,
  as on the site.
- **First visit on a phone:** shows the add-to-home-screen steps (iPhone Safari, Android Chrome one-tap
  install, or "open in browser" inside Instagram/Facebook). Installed, it opens like an app named "NevkaR".

## Built from

`5.- CLEO/projects/clients/nevkar/card/build_card.py` (source of truth; do not hand-edit these files).
Run `python projects/clients/nevkar/card/build_card.py` from the CLEO folder, then commit here.

## Contact on the card

| Field | Value |
|---|---|
| Name | Noé Ceballos |
| Company | NevkaR |
| Phone | (816) 469-4380 (card + website only, CEO 2026-11-20, brain `b7cdc4f7`) |
| Website | https://nevkarauto.com |
| Address | 3818 S Denton Rd, Kansas City, MO 64133 |
| Hours | 24 hours a day, Sunday to Friday; Saturday = Midtown Service (913) 710-8929 |

## Files

| File | Purpose |
|---|---|
| `index.html`, `manifest.json` | Noé's card. One button: Show my QR code (opens the app QR). |
| `v/index.html`, `v/manifest.webmanifest`, `v/sw.js` | The customer app. |
| `qr-app.png` | On-page QR → `/v/`. |
| `qr-print-app.png` | 1000 px print QR → `/v/`. |
| `contact.vcf` | vCard 3.0, logo embedded; carries the app link as "Request a tow". |
| `badge.webp`, `logo.png`, `icon-*.png`, `favicon-32.png`, `og-image.jpg` | Brand images (from HQ keys `client/nevkar/logo`, `client/nevkar/logo-circle`). |

## Related

- Brand: `5.- CLEO/projects/clients/nevkar/brand/brand-and-voice.md`
- HubSpot: Company `334389993189` · Contact `521299966704`
- Supabase brain: `company_profiles` row `d1a07281-855e-4e49-a5c4-713c4f4d3a61`

---
Built by [Sharkitect Digital](https://www.sharkitectdigital.com)
