# Backend checklist

Dates are in the [Build plan](plan.md). Design references: [Backend](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/backend), [Database](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/database), [API](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/api), [Decisions](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/decisions).

Finish an iteration only when you can answer its **Explain it** questions without looking.

## 0. Setup (30–31 Dec)

- [ ] Node, npm and Docker work inside WSL
- [ ] NestJS app starts and answers one route
- [ ] Postgres runs with Docker Compose
- [ ] Prisma connects to it
- [ ] `.env` is ignored by git, `.env.example` is committed

**Explain it:** What is a module, a controller and a service? Why run Postgres in Docker?

## 1. Foundation (4–8 Jan)

- [ ] All 9 tables from [Database](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/database) are in the schema
- [ ] Unique rules: email, username, one account per user per currency, Paystack reference, idempotency key, one conversion per quote
- [ ] Money columns are whole cents
- [ ] Migration runs on an empty database
- [ ] Seed creates RandX's cash, fees and pool accounts
- [ ] Errors come back as `success`, `code`, `message`
- [ ] Request validation is on
- [ ] CI runs lint, tests and build

**Explain it:** Primary key vs foreign key vs unique? Why cents and not decimals?

## 2. Ledger (11–15 Jan)

- [ ] Test: a balanced transaction is saved
- [ ] Test: an unbalanced one is refused and nothing is saved
- [ ] Test: each currency balances on its own
- [ ] Test: balance is right for debit normal and credit normal accounts
- [ ] Transaction and entries are written in one database transaction
- [ ] Only the Ledger module writes entries
- [ ] No code edits or deletes an entry

**Explain it:** Why is a user's wallet credit normal? What does a database transaction guarantee?

## 3. Sign in (18–22 Jan)

- [ ] `POST /auth/signup`, with `USERNAME_TAKEN`
- [ ] `POST /auth/login`
- [ ] Resend sends the link
- [ ] Link tokens are random, expire and work once
- [ ] `GET /auth/verify` returns a JWT and creates the accounts
- [ ] Auth guard protects private routes
- [ ] Decide: does login reveal whether an email exists? Write it in [Decisions](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/decisions)

**Explain it:** What is inside a JWT? Can anyone read it? What stops someone changing it?

## 4. Top up (25–29 Jan)

- [ ] `POST /topups` saves a pending top-up, then returns the Paystack link
- [ ] `GET /topups/:id` only returns your own
- [ ] A tunnel lets Paystack reach your machine
- [ ] Webhook checks the signature against the raw body
- [ ] Amount and currency are checked
- [ ] Ledger entries, status and notification are saved in one transaction
- [ ] Test: the same webhook twice credits once
- [ ] Test: a fake signature is refused

**Explain it:** Why not trust the redirect? Why does Paystack send a webhook twice?

## 5. Wallet (1 Feb)

- [ ] `GET /wallet` shows ZAR always, others only with money
- [ ] CORS allows only your frontend

**Explain it:** What problem does CORS solve?

## 6. Quotes (8–12 Feb)

- [ ] `GET /rates`, with a plan for when Frankfurter is down
- [ ] Decide the fee and the rounding rule, and record both in [Decisions](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/decisions)
- [ ] `POST /quotes`, with `UNSUPPORTED_PAIR`
- [ ] `POST /quotes/:id/confirm`: owner, expiry, unused, enough money
- [ ] Both currencies balance in the ledger
- [ ] `Idempotency-Key` returns the saved response on a retry
- [ ] Decide: can two users send the same key? The table has no user column
- [ ] Test: two confirms at the same moment can't overspend

**Explain it:** Two R1,000 quotes, one R1,000 balance, confirmed together. What stops the second one?

## 8. History and notifications (22 Feb)

- [ ] `GET /wallet/history`, newest first
- [ ] `GET /notifications` with unread count
- [ ] `PATCH /notifications/:id/read`, only your own

**Explain it:** How could one user read another's data, and where do you stop it?

## 9. Ship (1–3 Mar)

- [ ] Swagger lists every endpoint
- [ ] Rate limit on sign up and login
- [ ] No secrets in git history
- [ ] Deployed on Railway with migrations run
- [ ] Paystack webhook points at the live URL
