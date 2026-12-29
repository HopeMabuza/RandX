# Frontend checklist

Dates are in the [Build plan](plan.md). Screens, colours and flows are in [Frontend](https://blockchain-journal-hope-mabuza.gitbook.io/blockchain-journal-hope-mabuza-docs/projects/randx/frontend).

Build each screen by hand. Finish an iteration only when you can answer its **Explain it** questions.

## Every screen

- [ ] Looks right on a phone and a laptop
- [ ] Has loading, error and empty states
- [ ] Works with the keyboard, inputs have labels
- [ ] Shows the "Demo · test mode · no real money" note

## 1. Foundation (7 Jan)

- [ ] React + Vite + TypeScript runs
- [ ] Tailwind works
- [ ] Colours `#0F2350`, `#1FC59A`, `#F7FBFA` and gold are theme tokens
- [ ] Montserrat headings, Inter body

**Explain it:** What is a component? What does Vite do?

## 2. Building blocks (15 Jan)

- [ ] Routes for each page
- [ ] Button (pill), Card, Input
- [ ] Practice: a small form that shows what you type

**Explain it:** Props vs state? What makes a component re-render?

## 3. Sign in (21–22 Jan)

- [ ] Sign up / in form with validation
- [ ] "Check your email" screen
- [ ] Verify page that stores the session
- [ ] "Link expired" screen with "Send me a new link"
- [ ] Protected routes
- [ ] Empty wallet: ZAR at R0
- [ ] Decide where the JWT is kept, and record why

**Explain it:** What is `useEffect` for? What is the risk of keeping a token in `localStorage`?

## 5. Wallet and top up (1–5 Feb)

- [ ] One API client that adds the token and reads error `code`
- [ ] App layout: Wallet, Convert, History, bell, avatar
- [ ] Balance card
- [ ] One function formats cents as money
- [ ] Top up form
- [ ] "Payment processing…" checks the status until it changes
- [ ] Success and failed screens
- [ ] Playwright: sign in and top up

**Explain it:** How do you handle a request that is loading, failed or done?

## 7. Convert (15–19 Feb)

- [ ] Amount and currency form, one side always ZAR
- [ ] Quote card: rate, fee, amount out
- [ ] Countdown as text and a bar
- [ ] Expired quote state
- [ ] Low balance state shows what you have
- [ ] Confirm button can't be double-clicked
- [ ] A retry reuses the same `Idempotency-Key`
- [ ] New balances appear on the same screen
- [ ] Playwright: convert

**Explain it:** How do you clean up a timer? Why must the countdown follow the server's expiry time?

## 8. History, notifications, landing (23–26 Feb)

- [ ] Transaction row and history list
- [ ] Notification panel with unread items
- [ ] No notifications state
- [ ] Landing page with today's rates

**Explain it:** Why does each list item need a `key`?

## 9. Ship (3–4 Mar)

- [ ] Deployed and pointing at the live API
- [ ] Refreshing on any page works
- [ ] Screenshots added to the README
