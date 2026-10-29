# Staff accounts and email

## Current access policy

- Administrators have read/workflow visibility across cases through `allows()`.
- Other staff need explicit case access where the route requires it. Shelter actions are additionally scoped to their linked shelter.
- Destructive retention and evidence deletion use `assigned()`: administrator-wide read access does not grant destructive authority over an unassigned case.
- Shared diary access also requires current survivor consent and an entry marked shared.

The [object-authorization matrix](https://github.com/layhadarries/Avenra/blob/tazio/docs/authorization-matrix-2026-10-27.md) documents route and action boundaries. Responders and administrators retain role-wide shelter-capacity updates; shelter accounts update only their own shelter.

## Configure sending email

Choose the SMTP provider and authorised sender; Gmail is not required. Use a dedicated transactional mailbox and the provider's app password or SMTP credential where required. Typical configurations are port 587 with STARTTLS or port 465 with implicit TLS (`ssl`). TLS verification remains enabled.

From an activated development environment:

```fish
python tools/configure_staff_mail.py
if test -f ~/.local/share/avenra-hosted/runtime.fish
    source ~/.local/share/avenra-hosted/runtime.fish
else
    source ~/.local/share/avenra-dashboard/runtime.fish
end
```

The wizard prefers the hosted runtime when it exists, otherwise the local dashboard runtime. Check which environment you intend to configure first. If neither exists, complete [developer setup](https://github.com/layhadarries/Avenra/wiki/Developer-setup) for a local runtime.

The wizard asks for the public HTTPS origin, SMTP host/port/TLS mode, username, authorised From address and a hidden credential. It saves to a private mode-0600 operator file and sends no email. Configure SPF, DKIM and DMARC as supported by the provider. SMTP acceptance does not establish inbox delivery.

## Invite staff

Load the private runtime for the dashboard that will serve the invitation, then run:

```fish
make staff-setup
```

The guided setup asks for admin/responder/shelter, account details and role-specific access information, then confirmation before creating and emailing the invitation. Responders can receive explicit case-code grants. Shelter staff must be linked to an existing shelter ID. A case code identifies a case; it is not a password. Invitees cannot choose their own role or permissions.

Use the hosted runtime for hosted accounts. Do not provision into local SQLite while sending links to an application using a different database. New installations need their own persistent application, MFA and queue-encryption keys; preserve working keys across upgrades.

Invitation and password-recovery emails include the Avenra logo and a plain-text fallback. The invitee creates a password, completes authenticator enrollment and saves recovery codes privately before entering the workspace. Resending an invitation invalidates previous pending links; invitation links expire after 24 hours and are single-use.

## Password recovery and MFA

**Forgot your password?** sends eligible active staff a 15-minute, single-use link. Resetting preserves roles, assignments and authenticator enrollment, revokes existing sessions and requires the usual password-plus-MFA sign-in. Responses do not disclose whether an account exists. Disabled or unactivated accounts cannot use password recovery to activate themselves.

Reset and invitation secrets use URL fragments, which the page clears; do not put these URLs in screenshots, logs or chat.

A lost authenticator uses saved recovery codes or the operator-only `staff-mfa-reset` process after independent identity verification. Email possession alone does not remove MFA. The [MFA recovery runbook](https://github.com/layhadarries/Avenra/blob/tazio/docs/staff-email-invitations.md#operator-only-mfa-reset) documents that process; its older stage-level deployment notes are historical.

## Account operations

Account provisioning remains an operator CLI workflow. Disabling an account revokes sign-in/session authority and pending invitations while preserving records for review. Global sign-out and survivor-device disconnection have their own controls.

Keep database URIs, SMTP credentials, keys, invitation/recovery URLs and real survivor information out of Git and public documentation. Verify actual email receipt and the intended hosted sign-in flow separately from local fixture tests.
