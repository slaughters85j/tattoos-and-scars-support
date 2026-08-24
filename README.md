# Tattoos and Scars — Support Page

Static support page for **Tattoos and Scars**, the private iOS pocket CRM for the
people you meet at places. Served publicly via Vercel; used as the App Store
Connect **Support URL** and **Privacy Policy URL**.

## Contents
- `index.html` — the support page (self-contained; inline CSS/JS, no build step)
- `privacy.html` — the privacy policy
- `icon.png` — header logo (app icon)
- `favicon.png` — browser tab icon

## Deploy (Vercel)
No build required — this is a static site.
- **Framework preset:** Other
- **Build command:** none
- **Output directory:** `.` (repo root)

Import this repo in Vercel once; pushes to `main` auto-deploy thereafter.

## Note
The support email is assembled from character codes at runtime and never
appears as a literal string in the served HTML, to deter automated scrapers.
