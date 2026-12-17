# TENTEN

One account and one balance for a set of real-money skill games, where each game runs on its own server.

**Live:** https://tenten.run

## What it is

TENTEN is the hub of a small skill-gaming platform. It handles sign-up, login, player balances, payouts, creators and the admin panel, then hands a logged-in player to a separate game server (1v1 FIFA, Pong, Kurver, Puz Royale) with a one-time token. The game servers report results back, and TENTEN keeps the balance, the ledger and the leaderboard.

## Key features

- **Accounts and sessions** – email and password sign-up (bcrypt), session cookies backed by a Postgres sessions table, profile with avatar.
- **Game handoff** – a one-time game token is issued per launch and passed to the game server in the URL fragment, so it never reaches server logs or the `Referer` header.
- **Balances and payouts** – a cashable winnings balance and a separate, non-cashable Refund Balance; every change is written to a balance ledger. Players request payouts to a PayPal email, and admins mark them paid.
- **Paid Pong entries** – Stripe Checkout and a signed Stripe webhook; results are credited server-side against a fixed 20-match difficulty cycle, and every match end is written to an audit table.
- **FIFA 1v1 matches** – match rooms with chat and a dispute flow; admins read the chat and resolve disputes through the FIFA service's admin bridge.
- **Creator program** – 6-character referral codes (no look-alike characters), a creator dashboard, and referred users and creator reimbursements tracked in the admin panel.
- **Engagement and admin** – Top Winners leaderboard (week / month), browser push notifications when an opponent is waiting, an installable web app manifest, and an admin panel for users, per-user history, payouts, creators and disputes, protected by an admin key that lives only in an environment variable.

## Tech stack

- **Frontend:** static HTML, CSS and JavaScript, service worker for push notifications, web app manifest
- **Backend:** Node.js serverless functions (`api/`) on Vercel; `bcryptjs`, `cookie`, `uuid`
- **Database:** Neon Postgres (`@neondatabase/serverless`)
- **Payments:** Stripe Checkout and webhooks; payouts to PayPal recorded through the admin panel
- **Hosting:** Vercel; the game servers run separately (Render and Vercel)

## Architecture

- **Frontend** – static pages (`index.html`, `signup.html`, `login.html`, `profile.html`, `creator.html`, `top-winners.html`, `fifa-match.html` and the `admin*.html` pages), with clean URLs from `vercel.json`.
- **Backend** – serverless functions in `api/`. To stay within the Vercel Hobby plan's 12-function limit, smaller endpoints (logout, token, creator, push, support, leaderboard) are routed through `api/auth-misc.js`; files starting with `_` are shared modules, not endpoints.
- **Database** – Neon Postgres: users, sessions, game tokens, balance ledger, match results, FIFA matches and disputes, creators, push subscriptions and support messages. Schema changes are applied from code (`CREATE TABLE IF NOT EXISTS` / `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`); there is no separate migration tool.
- **Payments** – Stripe Checkout for Pong entries, confirmed by webhook; payout requests are paid out by an admin and recorded against the user's balance.
- **Hosting** – Vercel for the hub; each game is its own deployed service that receives the player's token and reports back.

```mermaid
flowchart LR
  U[Player browser] -->|pages + API| T[TENTEN on Vercel]
  T --> DB[(Neon Postgres)]
  T -->|Checkout| S[Stripe]
  S -->|webhook| T
  U -->|one-time token| G[Game servers: FIFA 1v1, Pong, Kurver, Puz Royale]
  G -->|results, push alerts| T
  A[Admin panel] -->|admin key| T
```

## My role

I designed, product-managed and built this using AI-assisted development (Claude Code). I own the product, design and architecture decisions.

## Run locally

Requirements: Node.js and the [Vercel CLI](https://vercel.com/docs/cli).

```bash
npm install
cp .env.example .env   # then fill in your own values
npm run dev            # runs `vercel dev`
```

Environment variables (names only; see `.env.example`):

`DATABASE_URL`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `ADMIN_KEY` (at least 32 characters, or every admin call is refused), `FIFA_SERVICE_URL`, `VAPID_PUBLIC_KEY`, `TENTEN_TEST_MARK_CHARGED` (test tools only; leave unset)

## Screenshots

Screenshots go in [`docs/screenshots/`](docs/screenshots/).
