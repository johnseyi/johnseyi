<img src="assets/header.svg" alt="John Oluwaseyi, software engineer in Kampala, Uganda" width="100%">

## Full-stack developer · TypeScript, Laravel and Flutter

I'm John Oluwaseyi. I build web and mobile apps that keep working when the connection drops. At **Okelcor GmbH**, I'm the sole software engineer behind a German tyre exporter's storefront, payments API and mobile tools. The API is covered by around 1,180 automated tests.

Based in **Kampala, Uganda** · Open to international remote roles and relocation

[Portfolio](https://johnseyi.github.io/) · [LinkedIn](https://www.linkedin.com/in/johnoluwaseyi/) · [Email](mailto:leojohnseyi@gmail.com)

## Code you can explore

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

**Century Cinemax · Keeping the box office moving.** On a two-person team, I built offline ticket scanning and moved tax invoicing and Mobile Money callbacks into background queues so slow external services don't block the sales desk.

[Read the case studies and see the architecture diagrams](https://johnseyi.github.io/#work)

## Tools I use

- **Web and mobile:** TypeScript, React, Next.js, React Native, Flutter, Dart
- **Backend and data:** PHP, Laravel, Node.js, PostgreSQL, Redis, IndexedDB
- **Payments and delivery:** Stripe, Adyen, Mobile Money, Docker, GitHub Actions
