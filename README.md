# PickCarely

**A location-first beauty marketplace: clients find independent beauty professionals near them on a map, and professionals get a free business page that brings them clients from their own area.**

> This repository is a showcase only. The source code is private.
> [עברית](README.he.md)

---

## Stack / Layers

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript, Vite, CSS Modules, mobile-first, Hebrew-first RTL |
| Mobile apps | Capacitor 8: one codebase for Android, iOS and the web |
| Map | Leaflet with OpenStreetMap tiles |
| Backend | Firebase Authentication and Cloud Firestore, with security rules |
| Languages | Hebrew, English, Arabic, Spanish, Russian (RTL and LTR) |
| Tests | Vitest unit tests, TypeScript strict build, ESLint |
| Delivery | GitHub Actions: signed Android build to Google Play. Codemagic: iOS build to App Store Connect |

## Features

**For clients**
- **Map of nearby businesses.** Hair, nails, brows, lashes, makeup, facials, laser, pedicure, cosmetics, and courses and training. Tap a pin to open the business page.
- **Search by treatment**, with categories and popular searches.
- **Options.** Post a request (treatment, area, time). A nearby professional replies with a price and a time slot.
- **Happy Hour deals.** Last-minute discounts from nearby businesses.
- **Favorites and one-tap contact** from the business page.
- **Beauty magazine** with tips and trends.
- **Accessibility.** Larger text, high contrast and dark mode.

**For beauty professionals**
- A business page with a permanent, shareable link.
- A dashboard for services, hours, gallery, deals and inquiries, with a "next step" guide.
- A badge for professionals who also teach courses, and a courses section on the business page.
- A personal appointment diary (day, week and month views, recurring appointments, reminders). The diary is stored on the device.

## Walkthrough

| | |
|---|---|
| ![Home screen](docs/images/01-home.webp) | ![Map](docs/images/02-map.webp) |
| **Home.** Categories, the current Happy Hour deal and businesses close to the user. | **Map.** Nearby businesses as pins, with a distance-sorted list underneath. |
| ![Search](docs/images/03-search.webp) | ![Provider dashboard](docs/images/04-provider-dashboard.webp) |
| **Search.** Treatment categories and popular searches. | **Provider dashboard.** Profile, services and hours, gallery, inquiries and deals in one place. |

All businesses in the screenshots are fictional demo data.

## Architecture

```mermaid
flowchart LR
  subgraph Client["One React + TypeScript codebase"]
    W[Web app]
    A[Android app]
    I[iOS app]
  end
  W & A & I --> AUTH[Firebase Authentication]
  W & A & I --> DB[(Cloud Firestore<br/>businesses, services, deals, reviews)]
  W & A & I --> MAP[Leaflet + OpenStreetMap]
  A & I --> DEV[On-device storage<br/>diary, reminders]
  GH[GitHub Actions] --> PLAY[Google Play]
  CM[Codemagic] --> ASC[App Store Connect]
```

- The same build output runs as a website and, wrapped by Capacitor, as native Android and iOS apps.
- Business pages, services and deals live in Firestore. Access is enforced by Firestore security rules, not by the client.
- Releases are built in CI. Every store release goes through a manual test build first.

## Privacy & Security

- No secrets in the client bundle beyond Firebase's public web configuration. Signing keys and API keys live only in CI secrets.
- Firestore security rules are deny-by-default. A business page, its photos and its deals can be changed only by the business owner, and a review or favorite only by its author. Server-managed collections are read-only to clients.
- The appointment diary stays on the device and is not uploaded.
- Website analytics are cookie-free and collect no personal identifiers: page path, referring site and campaign tags only. They are not active in the mobile apps.
- Test and review accounts are hidden from the public app and left out of the statistics.

## Links

- Website: https://pickcarely.siteflys.com
- Contact: siteflys@gmail.com

---

Built with Claude Code.

© All rights reserved. See [LICENSE](LICENSE).
