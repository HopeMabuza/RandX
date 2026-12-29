# Build plan

**30 December 2026 to 5 March 2027.** 5 weekdays a week, 3–4 hours a day.

**v1 is done when** a user can sign in, add money and convert it ([Planning](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/planning)).

Detail lives in the [backend checklist](plan-backend.md) and the [frontend checklist](plan-frontend.md).

## How each day works

1. Open this page and find today's date (10 min).
2. Say what you're about to build, in your own words, before typing.
3. Try it yourself for 30 minutes before asking for help. Ask for a hint, not the code.
4. Tick the boxes you finished.
5. Write 3 lines in the [Devlog](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/devlog): did, broke, learned.

**Behind?** Don't cram. Move the unfinished box to the next Friday, which is for catching up.

## Iterations

| # | Dates | Goal | You can show |
| - | ----- | ---- | ------------ |
| 0 | 30–31 Dec | Setup | API runs, Postgres runs |
| 1 | 4–8 Jan | Foundation | Tables exist, CI is green |
| 2 | 11–15 Jan | Ledger | Tests prove money balances |
| 3 | 18–22 Jan | Sign in | Magic link to an empty wallet |
| 4 | 25–29 Jan | Top up API | A test payment reaches the ledger |
| 5 | 1–5 Feb | Wallet and top up screens | Top up in the browser |
| 6 | 8–12 Feb | Quotes API | Conversion works through the API |
| 7 | 15–19 Feb | Convert screens | Convert in the browser |
| 8 | 22–26 Feb | History and notifications | All of v1 works |
| 9 | 1–5 Mar | Ship | Live link and README |

This is longer than the 5 weeks in [Planning](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/planning): it leaves room to write the code yourself and understand it.

## Day by day

### 0. Setup

- [ ] **Wed 30 Dec**: check Node, npm and Docker in WSL. Create the repo folders. Start the NestJS app.
- [ ] **Thu 31 Dec**: run Postgres in Docker. Connect Prisma.
- Fri 1 Jan: holiday.

### 1. Foundation

- [ ] **Mon 4 Jan**: Prisma schema: users, magic links, accounts
- [ ] **Tue 5 Jan**: schema: the other six tables, first migration
- [ ] **Wed 6 Jan**: seed RandX's own accounts, error format
- [ ] **Thu 7 Jan**: React + Vite + Tailwind, colours and fonts
- [ ] **Fri 8 Jan**: GitHub Actions, catch up

### 2. Ledger

- [ ] **Mon 11 Jan**: work through Thandi's example on paper, list your test cases
- [ ] **Tue 12 Jan**: write the failing tests
- [ ] **Wed 13 Jan**: record a balanced transaction, refuse unbalanced ones
- [ ] **Thu 14 Jan**: work out balances from entries
- [ ] **Fri 15 Jan**: frontend: router, Button, Card, Input

### 3. Sign in

- [ ] **Mon 18 Jan**: sign up and log in endpoints
- [ ] **Tue 19 Jan**: send email, verify link, create accounts
- [ ] **Wed 20 Jan**: JWT and auth guard
- [ ] **Thu 21 Jan**: sign up and check email screens
- [ ] **Fri 22 Jan**: link expired screen, empty wallet, catch up

### 4. Top up API

- [ ] **Mon 25 Jan**: read the Paystack docs, start a payment
- [ ] **Tue 26 Jan**: `POST /topups` and `GET /topups/:id`
- [ ] **Wed 27 Jan**: webhook and signature check
- [ ] **Thu 28 Jan**: record it in the ledger, ignore repeats
- [ ] **Fri 29 Jan**: tests, catch up

### 5. Wallet and top up screens

- [ ] **Mon 1 Feb**: `GET /wallet`, API client
- [ ] **Tue 2 Feb**: app layout and balance cards
- [ ] **Wed 3 Feb**: top up screen
- [ ] **Thu 4 Feb**: processing, success and failed states
- [ ] **Fri 5 Feb**: first Playwright test, catch up

### 6. Quotes API

- [ ] **Mon 8 Feb**: rates from Frankfurter
- [ ] **Tue 9 Feb**: quote maths and tests
- [ ] **Wed 10 Feb**: confirm a quote
- [ ] **Thu 11 Feb**: idempotency keys
- [ ] **Fri 12 Feb**: the double-confirm problem

### 7. Convert screens

- [ ] **Mon 15 Feb**: convert form
- [ ] **Tue 16 Feb**: quote card
- [ ] **Wed 17 Feb**: countdown
- [ ] **Thu 18 Feb**: expired and low balance states
- [ ] **Fri 19 Feb**: Playwright, catch up

### 8. History and notifications

- [ ] **Mon 22 Feb**: history and notification endpoints
- [ ] **Tue 23 Feb**: history screen
- [ ] **Wed 24 Feb**: notification panel
- [ ] **Thu 25 Feb**: landing page
- [ ] **Fri 26 Feb**: run every flow end to end

### 9. Ship

- [ ] **Mon 1 Mar**: Swagger, security checks
- [ ] **Tue 2 Mar**: deploy API and database to Railway
- [ ] **Wed 3 Mar**: deploy frontend, live webhook
- [ ] **Thu 4 Mar**: README, screenshots, [API](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/api) page
- [ ] **Fri 5 Mar**: [Retro](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/retro)
