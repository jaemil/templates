# Payment decisions

Ask whether the product takes payments. Accept a clear answer from the brief. If payments are out of scope, skip payment packages, credentials and webhooks. If the answer is open, document what is undecided and continue independent work.

## Clarify the flow before selecting a provider

1. **What is being sold and who pays whom?** Identify the product or service, payer, recipient and any marketplace split.
2. **When is money due?** Ask about one-time payments, subscriptions, deposits, invoices, bank transfers, in-person collection or a combination. Identify who confirms payment.
3. **Where does checkout happen?** Record web, iOS or Android, sales regions, currencies and required payment methods. For native purchases, check applicable [Apple](https://developer.apple.com/app-store/review/guidelines/) and [Google Play](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en) requirements for the product.
4. **What already exists?** Ask about the client's provider, accounts and invoicing system. If they want a recommendation, compare options against the confirmed flow. Leave the provider unset until chosen.
5. **What changes after payment?** Define fulfillment or access, receipts, failed attempts, cancellations, refunds and who handles exceptions.

For example, if staff confirm bank transfers manually, record the authorized confirmation and resulting order state. This flow may need no checkout SDK.

## Implement the approved integration

Follow the selected provider's current documentation. Keep amounts, currency and order ownership authoritative on the server. Verify provider events and reconcile the payment against the expected order before fulfillment. A browser redirect alone is insufficient proof. Handle retries, out-of-order notifications and duplicate events without granting access or sending a receipt twice. See [OWASP payment integration guidance](https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Payment_Gateway_Integration_Cheat_Sheet.html).

Use [isolated credentials](../infrastructure/ENVIRONMENT.md) and [test the agreed flow](../testing/API.md) in a sandbox. Check the real order state after success, cancellation, failure and a repeated event. Include subscription changes, deposits or refunds when selected.
