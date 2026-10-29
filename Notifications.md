# Notifications

## Delivery model

Web Push and SMS are independent opt-in channels. Each trusted contact has one active notification channel under the current outbox model; SMS is not an automatic Web Push fallback.

The authenticated worker processes at most one Web Push and one SMS job per tick when their respective channels are enabled. The existing minute schedule, provider limits and network availability can delay delivery. Current contact permission and location-sharing consent are rechecked before sending. No diary text or photos are included.

Distinguish local queueing, server receipt, provider acceptance, delivery and responder acknowledgement. Provider acceptance does not prove delivery or reading. Uncertain SMS sends are not automatically retried, avoiding duplicate alerts; do not reset historical jobs to pending for testing.

## Web Push

Web Push uses VAPID, encrypted subscriptions and explicit trusted-contact enrollment. Follow the [Web Push guide](https://github.com/layhadarries/Avenra/blob/tazio/docs/web-push.md) for configuration and worker details. Preserve existing keys and the current scheduler when upgrading.

## SMS status

The last recorded demonstration received a Twilio console test SMS, but Avenra custom alert SMS requests were blocked by trial error **572006**. That trial permitted predefined templates rather than arbitrary alert messages. Successful Avenra SMS delivery remains unverified.

See [Twilio error 572006](https://www.twilio.com/docs/api/errors/572006). A permitted sender/account configuration and an actual application-message receipt are required before reporting delivery as working.

## Configure Twilio privately

1. Follow [Twilio SMS onboarding](https://www.twilio.com/docs/usage/trials/try-out-sms). Obtain the Account SID, Auth Token and SMS-capable sender. Check trial/account restrictions, recipient eligibility and sender registration requirements.
2. This adapter supports South African `+27` recipients. Configure the intended deployment's [Messaging Geographic Permissions](https://www.twilio.com/docs/messaging/guides/sms-geo-permissions) accordingly and review usage/billing limits.
3. Run the private wizard from the activated environment. It checks formats, asks before enabling billable SMS and sends nothing:

```fish
python tools/configure_sms.py
if test -f ~/.local/share/avenra-hosted/runtime.fish
    source ~/.local/share/avenra-hosted/runtime.fish
else
    source ~/.local/share/avenra-dashboard/runtime.fish
end
python tools/sms_test.py
```

The last command is a dry run. The configuration wizard prefers the hosted runtime when present; use the intended environment deliberately.

4. In trusted-contact setup, enable emergency SMS only after the contact agrees. Existing contacts default to disabled. The UI checkbox records the survivor's attestation of permission, not independent recipient verification. Honour opt-outs and provider suppression rules.
5. An optional actual send is billable and uses a consenting recipient:

```fish
read --prompt-str 'Consenting test recipient (+27...): ' TEST_RECIPIENT_PHONE
set -gx TEST_RECIPIENT_PHONE "$TEST_RECIPIENT_PHONE"
python tools/sms_test.py --send
set -e TEST_RECIPIENT_PHONE
# Check a returned message ID without sending again:
# python tools/sms_test.py --status SM...your-returned-message-id...
```

Do not substitute an unrelated trial template for an emergency alert or describe a rejected message as delivered. Live testing, account upgrades and paid resources are separate operator actions.

## Weather gesture and location

The experimental four-tap weather alert saves without waiting for GPS. Optional one-shot emergency GPS requires a separate setup opt-in and current location-sharing consent. A selected weather place is never an emergency location. Late fixes are authenticated, best-effort updates to the original alert, not new alerts or repeat notifications.

See the [weather-tap design and historical evidence](https://github.com/layhadarries/Avenra/blob/tazio/docs/stage-6-release.md#weather-tap-location-follow-up-local-verification-no-deployment). Phone/browser compatibility and closed-app background delivery require their own evidence.
