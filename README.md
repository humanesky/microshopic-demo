# My shop

This repo is your shop. Edit the files here, and the shop follows. It runs on [Microshopic](https://github.com/humanesky/microshopic) and Cloudflare, with payments through Stripe Checkout.

> **Microshopic is in early development.** Use a Stripe sandbox key for now, so no real money is involved.

## Change your shop

You can edit everything on your git platform's website. If Cloudflare is connected to this repo, each change you commit to the main branch goes live by itself.

| To | Do this |
|---|---|
| Change the shop's name, currency or shipping prices | Edit `shop.toml` |
| Change a product | Edit its `product.md` in `products/` |
| Add a product | Add a folder to `products/` with a `product.md` file. The folder name becomes the product's address. |
| Add pictures | Upload JPEG or PNG files to the product's folder. `main.png` or `main.jpg` is shown first. |
| Mark a product as sold | Set `status = "sold"` in its `product.md` |

A product file looks like this:

```markdown
+++
name = "Blue mug"
price = "24.00"
+++

Hand-thrown stoneware, 350 ml.
```

The [product file guide](https://github.com/humanesky/microshopic#product-files) lists all the settings.

## If something is wrong

A mistake in a file stops the update, and your live shop stays as it was. The error names the file and the line, and explains how to fix it. Look for it in the Cloudflare build log or, on GitHub, in the **Actions** tab.

## Keep your Stripe key out of this repo

Store the key only in Cloudflare, as a secret named `STRIPE_SECRET_KEY`: open your Worker, then **Settings > Variables and Secrets**. If a key ever ends up in a file here, replace it in Stripe. Deleting the file isn't enough, because the repo keeps its history.

We recommend making this repo private. In a public one, anyone can see hidden products, old prices and any location data in your original photos.
