# Avenra documentation

**A new avenue to support.** Avenra pairs the Clear Sky mobile Progressive Web App with an authorised staff dashboard. It began as an FNB hackathon GBV-track project.

These guides describe ongoing personal development on [`tazio`](https://github.com/layhadarries/Avenra/tree/tazio). The repository's `main` branch remains the preserved hackathon snapshot. The wiki is shared repository documentation, stored separately from both application branches.

## Guides

| Guide | Start here for |
| --- | --- |
| [Developer setup](https://github.com/layhadarries/Avenra/wiki/Developer-setup) | Installing dependencies, creating an isolated local runtime and working on `tazio`. |
| [Staff accounts and email](https://github.com/layhadarries/Avenra/wiki/Staff-accounts-and-email) | SMTP configuration, invitations, case access, passwords and MFA. |
| [Notifications](https://github.com/layhadarries/Avenra/wiki/Notifications) | Web Push, Twilio SMS, contact permission and delivery semantics. |
| [Deployment and recovery](https://github.com/layhadarries/Avenra/wiki/Deployment-and-recovery) | Hosted architecture, upgrades, key custody and recovery verification. |
| [Verification and status](https://github.com/layhadarries/Avenra/wiki/Verification-and-status) | CI evidence, local test commands and what remains unverified. |
| [Architecture and roadmap](https://github.com/layhadarries/Avenra/wiki/Architecture-and-roadmap) | Source layout, technical references and work before a real-world pilot. |

## Demo links

- [Clear Sky PWA](https://avenra-delta.vercel.app/survivor/)
- [Staff dashboard](https://avenra-delta.vercel.app/login)
- [Installation guide](https://avenra-delta.vercel.app/survivor/install.html)
- Public app QR: [PNG](https://github.com/layhadarries/Avenra/blob/tazio/static/survivor/clear-sky-app-qr.png) · [SVG](https://github.com/layhadarries/Avenra/blob/tazio/static/survivor/clear-sky-app-qr.svg)

The public QR opens the app; it does not authorise a device. Pairing requires a separate expiring, single-use invitation from authorised staff. Installing a PWA does not guarantee that it runs in the background while closed.

Use fictional names, contacts, incidents, notes and photos in demos and tests. Avenra is a prototype, not an emergency-response guarantee or approved operational case-management system.

## Reading the evidence

The latest verified application checkpoint is `bf26d70`, whose [push CI run](https://github.com/layhadarries/Avenra/actions/runs/40860446230) passed all four jobs on 2026-10-29. Branch CI, hosted deployment and real notification delivery are separate claims; see [verification and status](https://github.com/layhadarries/Avenra/wiki/Verification-and-status).

The repository's [`docs/`](https://github.com/layhadarries/Avenra/tree/tazio/docs) contains versioned design notes and historical stage reports. Read their dates and scope before treating an older checkpoint as current behaviour. Source links in this wiki explicitly target `tazio`.
