# Backend

Read [API boundaries](API.md) to choose which operations belong on the server. For a new project-owned service, host Next.js in the target's [`web/` workspace](../web/NEXTJS.md). A mobile client can use the same host without a browser UI. Keep existing service contracts when they already meet the brief.

| Requirement | Guide |
| --- | --- |
| A shared typed API or a reusable server procedure | [oRPC](ORPC.md) |
| Sign-in, invitations or access rules | [Authentication](AUTH.md) |
| Verification, password recovery, receipts or notifications | [Resend and React Email](EMAIL.md) |
| Attachments and shared media | [Railway Buckets](STORAGE.md) |
| Public writes, authentication or expensive calls | [Rate limiting with Railway Redis](RATE-LIMITING.md) |
| Invoices, online checkout or paid access | [Payment decisions](PAYMENTS.md) |
| Persistent records and shared input rules | [Prisma](../packages/db/AGENTS.md) · [Zod](../packages/schemas/AGENTS.md) |

Keep provider credentials and the Prisma client on the server. Follow [environment setup](../infrastructure/ENVIRONMENT.md) and [Railway hosting](../infrastructure/RAILWAY.md) for the selected services. Verify [API behavior](../testing/API.md) through the same interfaces that clients use.
