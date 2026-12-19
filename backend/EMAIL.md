# Transactional email

Use **Resend** for delivery and **React Email** for templates. Confirm the triggering events, sender domain, recipients, action destinations and languages. Reuse this setup for [authentication](AUTH.md). A translated UI and translated email are independent choices.

## Send from the server

1. Configure a verified sending domain and server-only `RESEND_API_KEY` in each [environment](../infrastructure/ENVIRONMENT.md). Limit staging delivery to approved test destinations.
2. Keep [React Email](https://react.email/docs/introduction) components in `web/src/emails/`. Pass the recipient's locale explicitly, translate the subject and body together, and build links using the correct environment origin. Check the fallback language and plain-text content.
3. Call [Resend from Next.js](https://resend.com/docs/send-with-nextjs) in server code after the operation is authorized. Derive recipients from the business event. Use a distinct [idempotency key](https://resend.com/docs/dashboard/emails/idempotency-keys) per intended message and reuse it for retries of that message.
4. Record the event reference, result and provider message ID when available. Handle provider errors without repeating the underlying business action. Keep tokens, message bodies and private links out of logs.

## Check a real flow

Capture the rendered message in a local test inbox. Verify the recipient, language and action URL. For an invitation, follow the link and check the expected account and environment. Use [Resend test addresses](https://resend.com/docs/dashboard/emails/send-test-emails) to exercise delivery and bounce events. Test that retrying a failed send does not create a second invitation.
