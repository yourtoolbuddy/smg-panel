# SMG Panel — starter website

A responsive, white-premium social media promotion and creator marketplace frontend.

## Run locally

Open `index.html` in a browser. No build step is required.

## Deploy free on Cloudflare Pages

1. Create a GitHub repository and upload `index.html` and this README.
2. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository.
4. Framework preset: **None**. Build command: leave blank. Build output directory: `/`.
5. Deploy. Cloudflare will provide a `*.pages.dev` URL.

You can also use Cloudflare Pages direct upload and upload the contents of this folder.

## Current demo functionality

- Responsive landing page and service catalogue.
- Customer demo signup/login (browser-local only).
- Campaign request submission and order history (browser-local only).
- Creator marketplace sample cards and demo collaboration requests.
- Creator profile form.
- Demo wallet balance (not real money).
- Demo admin order-status controls.
- Support form and policy preview.

## Before accepting real users or payments

This is a frontend prototype, **not a production backend**. Browser localStorage is not secure and does not synchronize across devices. Do not accept real deposits or claim real campaign delivery yet.

Production checklist:
1. Connect Supabase Auth and Postgres; enforce Row Level Security for every table.
2. Create server-verified roles (`customer`, `creator`, `admin`). Never trust a role supplied by the browser.
3. Add tables for profiles, services, orders, order_events, creator_listings, creator_applications, wallet_ledger, payment_events and support_tickets.
4. Integrate an approved payment provider using server-created payment orders, signature verification and verified webhooks. Never credit a wallet from a client-side button.
5. Implement refunds, chargeback handling, tax/invoice records, creator payout KYC and payout reconciliation.
6. Verify creator identity and social account ownership before publishing creator listings.
7. Offer genuine ad placements and creator partnerships only; do not sell bots, fake accounts, artificial views or guaranteed engagement. Review each social platform's current policies.
8. Publish legally reviewed Terms, Privacy, Refund/Cancellation and Creator/Advertiser agreements.
9. Add rate limiting, audit logs, abuse reporting, moderation, backups and monitoring.
10. Configure a real domain, analytics and transactional email.

## Suggested free-tier stack

- Frontend: Cloudflare Pages
- Authentication/database: Supabase (free tier subject to quotas)
- Server logic: Supabase Edge Functions or Cloudflare Workers
- Payments: a supported provider after business and website approval; transaction fees apply.

Never put Supabase service-role keys, payment secrets or private credentials in frontend code.
