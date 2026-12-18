# Microshopic demo

A demo shop for [Microshopic](https://github.com/humanesky/microshopic), a tiny open-source shop for Cloudflare with Stripe Checkout.

> **Status: early test.** The page is a placeholder and checkout isn't built yet. `vendor/` holds a test build of Microshopic for Linux, until there is an npm package.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/humanesky/microshopic-demo)

Nothing here is for sale. The demo uses a Stripe sandbox, so no real payments are possible.

## Edit the shop

- `shop.toml` has the shop's name and currency.
- `products/` has one folder per product, with its text and pictures.

The [product file guide](https://github.com/humanesky/microshopic#product-files) explains the settings.

## Keep your Stripe key out of this repo

Anyone can read a public repo, including its history. Store the key as a Cloudflare secret named `STRIPE_SECRET_KEY`, never in a file here. If a key ever ends up in a commit, replace it in Stripe, because deleting the file isn't enough.

## Run it on Linux

```sh
npm ci
npm run build
npx wrangler dev
```

## License

[MIT](LICENSE)
