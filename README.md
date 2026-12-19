# Microshopic demo

This is the demo shop for [Microshopic](https://github.com/humanesky/microshopic), a tiny open-source shop for Cloudflare with Stripe Checkout.

The products aren't real. Payments go to a Stripe sandbox, so no money is involved. To try the checkout, pay with Stripe's test card `4242 4242 4242 4242`, any future expiry date and any CVC.

## Want your own shop?

Don't copy this repo. Start from the [shop template](https://github.com/humanesky/microshopic/tree/main/template) instead: the [Microshopic README](https://github.com/humanesky/microshopic#readme) has a button that sets it up for you.

## For maintainers

Merging to `main` doesn't update the live demo. After a merge, deploy it by hand:

```sh
npm ci
npm run build
npm run deploy
```

The Worker's `STRIPE_SECRET_KEY` secret must always be a sandbox key.
