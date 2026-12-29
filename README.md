# RandX

> Rand in, world out. A wallet API.

RandX is a multi-currency wallet. Users top up in South African rand (ZAR) with a
card, then convert to currencies like USD, EUR and GBP, or back into rand.

> Work in progress. This is a demo project in test mode, so no real money moves.

## What users can do

- Sign in with a magic link (no password)
- Top up their ZAR wallet with a test card
- See the current exchange rates (they update once a day)
- Get a conversion quote that's locked for 30 seconds, then confirm it
- See their balances, transaction history and in-app notifications

## How it works

- Money is only added once Paystack confirms the payment through a signed webhook
- Every transaction is recorded in a double-entry ledger
- Idempotency stops the same payment or conversion being processed twice

## Planned tech

- **Backend:** NestJS, TypeScript, PostgreSQL, Prisma
- **Frontend:** React, Vite, Tailwind
- **Services:** Paystack (test mode), Frankfurter, Resend
- **Testing:** Jest, Playwright
- **Shipping:** Docker, GitHub Actions, Railway
- **Docs:** OpenAPI

## Docs

[RandX design and journal](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx): research, decisions, database and API.

## Status

Research done. Planning and setup in progress.
