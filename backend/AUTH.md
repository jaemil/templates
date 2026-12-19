# Authentication and access

Ask who can use each feature without an account and who needs to sign in on web, iOS and Android. Public access needs no account infrastructure. A guest who keeps data after registration needs a transfer rule. For existing accounts, identify the identity provider and how the server validates sessions.

## Select the methods

For a new identity service, use [Better Auth](https://better-auth.com/docs/installation). Allow multiple methods. Confirm support in the installed version's [plugin documentation](https://better-auth.com/docs/plugins) for each required platform.

| Method | Decisions that affect setup |
| --- | --- |
| Email and password | Registration, optional username, verification and reset delivery |
| Passwordless email | Magic link, one-time code or both, expiry and return destination |
| Phone | SMS provider, verification and recovery |
| Social sign-in | Providers such as Apple, Google, GitHub, Microsoft or Discord, app registrations and callback URLs |
| Passkeys | Supported devices, relying-party domain, enrollment and recovery |
| Enterprise sign-in | Identity provider, OIDC or SAML, organization membership and provisioning |
| Guest session | Allowed actions and which records transfer at sign-up |
| Custom method | Provider contract and verified platform support |

Ask about open registration versus invitations, account linking, two-factor recovery, roles and organizations only when relevant. Treat machine credentials separately from end-user sessions.

## Implement and verify

- Establish the server host and storage required by the chosen methods. Use the [Prisma workflow](../packages/db/MIGRATIONS.md) for schema changes when using the Prisma adapter. Configure [Next.js](https://better-auth.com/docs/integrations/next), trusted origins and callbacks for each environment.
- Use [Resend with React Email](EMAIL.md) for email flows and [shared rate limits](RATE-LIMITING.md) for sensitive endpoints. For [Expo](https://better-auth.com/docs/integrations/expo), use secure session storage and configure [return links](../app/NAVIGATION.md) when needed.
- Verify the session on the server. Put reusable helpers in `web/src/lib/` and use typed role builders for [oRPC](ORPC.md). Check access to the requested record on every protected read and write. See [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).
- Test sign-in and sign-out on each platform, an expired or revoked session, a denied cross-account operation and recovery for each chosen method.
