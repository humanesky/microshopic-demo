# Microshopic demo

This is the demo shop for [Microshopic](https://microshopic.com), a tiny open-source shop for Cloudflare with Stripe Checkout. See it at [demo.microshopic.com](https://demo.microshopic.com).

The products aren't real. Payments go to a Stripe sandbox, so no money is involved. To try the checkout, pay with Stripe's test card `4242 4242 4242 4242`, any future expiry date and any CVC.

## Want your own shop?

Don't copy this repo. [Get started](https://microshopic.com/docs/start) has a button that sets up a new shop for you.

## For maintainers

Cloudflare deploys every change on `main`. The Worker's `STRIPE_SECRET_KEY` secret must always be a sandbox key.
