# Architecture and roadmap

## Components

Avenra uses a Python/Flask backend with Gunicorn, a server-rendered staff dashboard and a vanilla HTML/CSS/JavaScript PWA. The PWA uses a service worker, IndexedDB and a web app manifest. Local development uses SQLite; the recorded hosted demo uses Supabase PostgreSQL through psycopg 3 over verified TLS on Vercel.

Staff authentication combines passwords, TOTP MFA and revocable sessions. Survivor-device pairing is separate from staff identity. Private diary access requires a vault passphrase; offline diary records are encrypted. Emergency queueing does not require vault unlock. Pillow validates photo uploads, with SHA-256 hashes used in evidence receipts.

SMTP handles invitations and recovery. Web Push uses VAPID and encrypted subscriptions; optional Twilio SMS has its own permission and durable outbox. See [notifications](https://github.com/layhadarries/Avenra/wiki/Notifications) for delivery semantics.

## Source layout

| Path | Responsibility |
| --- | --- |
| `avenra/controllers/` | HTTP routes and CLI commands. |
| `avenra/services/` | Business rules, transaction boundaries and providers. |
| `avenra/repositories/` | Parameterised persistence operations. |
| `avenra/models/` | Domain objects. |
| `templates/`, `static/js/`, `static/css/` | Staff dashboard. |
| `static/survivor/` | Clear Sky PWA, installation materials and public QR assets. |
| `sql/` | Additive hosted database migrations. |
| `tests/` | Unit, integration, browser and JavaScript contract checks. |
| `tools/` | Setup, deployment, verification and operational utilities. |
| `docs/` | Versioned design notes, evidence reports and historical checkpoints. |

Browse the [`tazio` source](https://github.com/layhadarries/Avenra/tree/tazio). Referrals and capacity updates have explicit service-owned commit/rollback boundaries. PostgreSQL's global advisory lock is retained until concurrency guarantees are measured.

## Before a real-world pilot

The demo and automated checks are engineering evidence, not operational approval. Remaining work includes:

- Independent security review and a scoped penetration test, followed by remediation and retesting.
- Safeguarding and incident-response ownership with trained monitoring and follow-up staff.
- Privacy assessment, lawful basis/consent language, retention/deletion policy, data-subject requests and breach-response procedures.
- Staff MFA/recovery exercises, access reviews, key lifecycle and audit-retention assessment.
- Provider-level backup verification, isolated restore drills, measured RPO/RTO and recovery ownership.
- Notification delivery, retry, rate-limit and escalation policies with accurate delivery-state reporting.
- Migration/import procedures, verified service-directory data and support ownership.
- Physical-device/browser accessibility testing and documented support limits.
- A controlled pilot plan with safety review, opt-in, consent withdrawal and a clear stop process.

Service listings do not guarantee availability or placement. App alerts are not emergency-service dispatch; provider acceptance is not delivery, and referral acceptance is not confirmed placement.

## Technical references

- [Security requirements and threat model](https://github.com/layhadarries/Avenra/blob/tazio/docs/SECURITY_REQUIREMENTS.md)
- [Object-authorization matrix](https://github.com/layhadarries/Avenra/blob/tazio/docs/authorization-matrix-2026-10-27.md)
- [Governance](https://github.com/layhadarries/Avenra/blob/tazio/docs/GOVERNANCE.md)
- [Data lifecycle and pilot gate](https://github.com/layhadarries/Avenra/blob/tazio/docs/stage-6-data-lifecycle-and-pilot-gate.md)
- [Private PWA design](https://github.com/layhadarries/Avenra/blob/tazio/docs/private-pwa-design.md)
- [Private storage and recovery](https://github.com/layhadarries/Avenra/blob/tazio/docs/stage-9-private-storage-and-recovery.md)
- [PWA pairing checkpoint](https://github.com/layhadarries/Avenra/blob/tazio/docs/hosted-pwa-pairing-checkpoint.md)
- [Sourced security research](https://github.com/layhadarries/Avenra/blob/tazio/docs/security-research-2026-10-27.md)

Stage documents retain the scope and deployment status recorded when written. Use [verification and status](https://github.com/layhadarries/Avenra/wiki/Verification-and-status) for the current verified checkpoint.
