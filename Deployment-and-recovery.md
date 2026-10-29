# Deployment and recovery

## Hosted architecture and branch scope

The recorded demo architecture uses Vercel and Supabase PostgreSQL over verified TLS. Hosted diary photos are stored privately in the database. A bounded, authenticated worker is invoked by the existing Supabase Cron schedule, with its credential held in Vault.

`main` remains the hackathon snapshot. Personal development continues on `tazio`; a successful branch push or CI run does not establish that those changes are deployed. Identify the intended source revision and environment for any separate deployment.

See the [Vercel deployment guide](https://github.com/layhadarries/Avenra/blob/tazio/docs/vercel-dashboard.md) and [deployment runbook](https://github.com/layhadarries/Avenra/blob/tazio/docs/stage-6-deployment-runbook.md). Their dated checkpoints describe the evidence available at that stage.

## Additive upgrades

Back up the intended target before migration. For the SMS-capability upgrade, `sql/010_contact_sms_opt_in.sql` belongs in the private `avenra` schema after the existing staff-MFA, survivor-vault and retention migrations. It adds an opt-in flag without opting contacts in.

Hosted startup requires the capability column. The major schema version remains 9, with an additive capability marker that preserves the previous source's version check for rollback. Retain the added column/marker on rollback. Preserve existing accounts, assignments, evidence and application keys; normal additive upgrades do not reset the database.

New installations must provision their own persistent application, MFA, offline-queue and push keys through the relevant runbooks. Do not regenerate working keys as a routine deployment step; restored encrypted rows also need the corresponding separately held keys.

## Private hosted configuration

The local `runtime.fish` is not uploaded automatically. Set required variables through the host's private configuration tools:

| Purpose | Configuration names |
| --- | --- |
| Public origin | `PUBLIC_BASE_URL` |
| Email | `SMTP_HOST`, `SMTP_PORT`, `SMTP_TLS_MODE`, `SMTP_USERNAME`, `SMTP_FROM`, `SMTP_PASSWORD` |
| Optional SMS | `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`, `AVENRA_SMS_ENABLED` |
| Existing controls | Preserve `SECRET_KEY`, MFA/queue/push keys, database TLS, worker credentials and the intended `AVENRA_WEBPUSH_ENABLED` setting. |

Enable SMS only as part of the explicit [notification setup](https://github.com/layhadarries/Avenra/wiki/Notifications). The current authenticated minute scheduler handles both channels; do not create a duplicate schedule. Verify heartbeat and real recipient receipt separately using fictional incident data.

Hosted builds use the hash-verified dependency installer. Check the actual provider build logs and deployed dependency inventory as well as local/CI results; see [dependency locking](https://github.com/layhadarries/Avenra/blob/tazio/docs/dependency-locking.md).

## Backup inventory

Hosted backup availability and an actual restore remain unverified. The current prerequisites are private Supabase Management API access with `backups_read` permission and an isolated restore target.

After privately setting `SUPABASE_ACCESS_TOKEN` and `SUPABASE_PROJECT_REF`, run:

```sh
python tools/check_hosted_recovery.py
```

The checker makes a read-only inventory request over verified TLS and emits allowlisted flags, counts and timestamps. Exit 0 means backup availability was observed, not that a restore succeeded. Keep provider metadata, identifiers, credentials and database contents out of public documentation.

## Recovery drill

Use the detailed [hosted recovery verification procedure](https://github.com/layhadarries/Avenra/blob/tazio/docs/hosted-recovery-verification.md). It covers:

- An isolated restore destination and fictional test markers.
- Blocking copied jobs, webhooks and outbound notifications before restoring.
- Actual PostgreSQL/PITR replay, schema and data checks.
- Separate recovery of keys and any private media outside database backups.
- Reconciliation of retention holds, deletions and revoked access.
- Measured recovery-point and recovery-time objectives (RPO/RTO).

Local SQLite restoration does not establish hosted PostgreSQL/PITR, private-media or key recovery. An inventory listing alone does not close these recovery requirements.
