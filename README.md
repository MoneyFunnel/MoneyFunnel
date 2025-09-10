# Money Funnel — eBook Storefront

This is a complete site that sells **The Referral Playbook (PDF)** with Stripe Checkout and many payment options (cards, Apple Pay, Google Pay, Cash App Pay, ACH, Link, and more via automatic methods).

## One‑minute deploy (pick one)

### Vercel
1. Create a new project from this folder.
2. Add an Environment Variable `STRIPE_SECRET_KEY` (test or live key).
3. (Optional) Add `DOMAIN_URL` if you want to override the domain in Checkout redirects.
4. Deploy. The Buy buttons call `/api/create-checkout-session` which returns a Stripe Checkout URL.

### Netlify
1. Add this repo/folder to Netlify.
2. Set `STRIPE_SECRET_KEY` in Site settings → Environment Variables.
3. Deploy. Frontend is static. The redirect in `netlify.toml` maps `/api/create-checkout-session` to the function.

## Local test
```bash
npm install
# Serve static files
npm run dev
# Use Netlify Dev if you want functions locally:
netlify dev
```

## Change the price
- Set env var `PRICE_ID` to use an existing Stripe Price.
- Or keep the default `unit_amount: 5000` ($50 USD) inside the function.

## Delivering the file
This demo shows the download link on `success.html` at `/downloads/The_Referral_Playbook.pdf`.
For real gating, store the file privately (e.g., S3) and send a time‑limited link from a webhook after `checkout.session.completed`.

## Legal & compliance
- You are selling a **real digital product** (this PDF). Referrals, if used, must be tied to actual sales with proper disclosures.
- No chain recruitment or pay‑to‑refer without a product.

