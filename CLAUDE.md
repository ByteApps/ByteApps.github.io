# CLAUDE.md

## Project Overview

Company website for **ByteApps** (Denver, Colorado), hosted on GitHub
Pages under the ByteApps org, served at **byteapps.com** as the repo's
custom domain (CNAME file present; the app repos' Pages trees, e.g.
graffito's companion, serve under byteapps.com/<repo>/ paths).

- **Stack**: single-file `index.html`, inline CSS, no frameworks or build tools
- **Theme**: dark slate with the Graffito bitcoin-orange accent (`--accent: #c47a1a`)
- **Icons**: `assets/icons/*.svg` are the product/app icons (shared lineage
  with the app repos' icon pipeline); `assets/favicon.svg` is the ByteApps
  "B" mark

## History

Until 2026-08-14 this repo held Salvador Guerrero's personal portfolio; that
site moved (full git history preserved) to `ObjSal/ObjSal.github.io`
([objsal.github.io](https://objsal.github.io)). guerrero.vip should forward
there, byteapps.com here.

## Conventions

- Keep it one page, no dependencies, readable without JavaScript.
- The brand is "ByteApps", without "LLC": use it in titles, headings,
  descriptions, link previews and contact lines, on every site and app.
- The company legal name is exactly "ByteApps LLC". Use it only where the
  legal entity is meant (the footer copyright line, licenses, legal pages,
  signing identities, store developer accounts). There it must match the
  Colorado SOS record, D&B (D-U-N-S 149902151), and the Apple/Google
  developer accounts. Contact email: contact@byteapps.com.
- Products list Graffito first, then Pi Tunnel (Mac menu bar app, its own
  Pages site at byteapps.com/pi-tunnel/); open-source Prime tools link to the
  ByteApps GitHub repos.
- The Graffito card carries the public beta links as store-style badge
  buttons (`assets/badges/testflight.svg` + `google-play.svg` — hand-drawn
  local SVGs, black-pill style, so the page stays dependency-free):
  TestFlight https://testflight.apple.com/join/WctNAbGu (iPhone + Mac) and
  the Play listing https://play.google.com/store/apps/details?id=com.byteapps.graffito
  (Android open testing). A trademark-attribution line sits under the card.
  At 1.0 launch, swap for the OFFICIAL "Download on the App Store" /
  "Get it on Google Play" badge artwork (the hand-drawn ones exist because
  no official TestFlight badge exists and the App Store badge would be
  wrong for a beta).

## Development

```bash
python3 -m http.server 8080  # then open http://localhost:8080
```
