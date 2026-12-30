<img src="assets/header.svg" alt="John Oluwaseyi, software engineer in Kampala, Uganda" width="100%">

## Full-stack developer · TypeScript, Laravel and Flutter

I'm John Oluwaseyi. I build web and mobile apps that keep working when the connection drops. At **Okelcor GmbH**, I'm the sole software engineer behind a German tyre exporter's storefront, payments API and mobile tools. The API is covered by around 1,180 automated tests.

Based in **Kampala, Uganda** · Open to international remote roles and relocation

[Portfolio](https://johnseyi.github.io/) · [LinkedIn](https://www.linkedin.com/in/johnoluwaseyi/) · [Email](mailto:leojohnseyi@gmail.com)

## Code you can explore

### [Tegeeza](https://github.com/johnseyi/tegeeza) · Next.js, TypeScript, PostgreSQL

A building maintenance platform. Occupants scan a QR sign to report a problem, managers assign the work, and the person who reported it confirms the fix. PostgreSQL row-level security keeps each organisation's data separate. The database, API and browser tests run in GitHub Actions.

[Database migrations and security tests](https://github.com/johnseyi/tegeeza/tree/main/supabase) · [Performance measurements](https://github.com/johnseyi/tegeeza/blob/main/docs/PERFORMANCE.md)

### [VerseFlow Studio](https://github.com/johnseyi/verseflow-studio) · React, WebAssembly, Perl

Scripture display for live services and OBS. It recognises spoken Bible references on the Mac itself, and automatic display needs two speech recognisers to agree.

[Decision logic](https://github.com/johnseyi/verseflow-studio/blob/main/web/desk.js) · [Race tests](https://github.com/johnseyi/verseflow-studio/blob/main/tests/desk.mjs)

### [Session Ledger](https://github.com/johnseyi/session-ledger) · Python, PostgreSQL, React, MQL5

A read-only journal for MetaTrader 5 demo quotes. It shows when a price is stale, survives restarts without losing or repeating messages, and replays saved sessions with the same result every time.

[Ingestion](https://github.com/johnseyi/session-ledger/blob/main/backend/sessionledger/ingest.py) · [Tests](https://github.com/johnseyi/session-ledger/tree/main/backend/tests)

### [WellaPath Mobile](https://github.com/Wellapath-org/wellapath-mobile) · Flutter, Dart, Hive

I volunteer on the WellaPath team as the mobile developer. I built the app so health workers can run assessments on the device. If the network is down at launch, the app can start with its last successfully saved configuration.

[Startup and offline fallback](https://github.com/Wellapath-org/wellapath-mobile/tree/main/lib/features/boot) · [Automated tests](https://github.com/Wellapath-org/wellapath-mobile/tree/main/test)

### [Humble Vessel Foundation and Clinic](https://github.com/johnseyi/humble-vessel-web) · Next.js, TypeScript, WordPress

I built a bilingual site for a clinic in Uganda. Donors receive payment instructions by email. Staff can then match each pledge to a mobile money or bank transfer before confirming the donation.

[English and Luganda routing](https://github.com/johnseyi/humble-vessel-web/blob/main/middleware.ts) · [Donation records](https://github.com/johnseyi/humble-vessel-web/blob/main/lib/wp-intents.ts) · [Demo](https://humble-vessel-web.vercel.app/en)

### [Uganda HIE](https://github.com/Uganda-Hie/uganda-hie) · Bank of Uganda BoU@60 hackathon

I built a health information exchange prototype with six role-based portals, using synthetic data. It demonstrates how a clinician can request emergency access to a record while leaving an audit trail for review.

[Demo](https://cool-smakager-893ca4.netlify.app/moh)

## Engineering decisions from my work

**Okelcor · Preventing duplicate sales.** A partner can record a sale offline and retry after a dropped connection. The app assigns an ID before the first upload and reuses it on every retry, so the same sale is recorded only once.

**Cinema platform in development · Keeping the box office moving.** On a two-person team, I built offline ticket scanning and moved tax invoicing and Mobile Money callbacks into background queues so slow external services don't block the sales desk.

[Read the case studies and see the architecture diagrams](https://johnseyi.github.io/#work)

## Tools I use

- **Web and mobile:** TypeScript, React, Next.js, React Native, Flutter, Dart
- **Backend and data:** PHP, Laravel, Node.js, PostgreSQL, Redis, IndexedDB
- **Payments and delivery:** Stripe, Adyen, Mobile Money, Docker, GitHub Actions
