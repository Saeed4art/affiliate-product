# Affiliate Product

A static affiliate storefront built from [Gearshelf Starter](https://github.com/Gearshelf/starter). Product pages and
buy buttons are generated from `data/products.json`; GitHub Actions builds and deploys the site to GitHub Pages.

## Publish

In **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**. Push changes to `main` to
publish at `https://saeed4art.github.io/affiliate-product/`.

## Add products

Add product objects to `data/products.json`. A title and at least one affiliate link are required:

```json
{
  "title": "Product name",
  "summary": "A short description.",
  "price": 2999,
  "category": "audio",
  "featured": true,
  "links": {
    "amazon": "https://amzn.to/your-link",
    "flipkart": "https://fkrt.it/your-link"
  }
}
```

Available categories and store details are in `data/store.json`. Product images can be added to `public/images/`; use
photos you own or have permission to use. The current catalog is empty until your products and affiliate links are added.

## Local development

```sh
npm install
npm run dev
npm run verify
```

The starter is licensed under MIT; see [LICENSE](LICENSE).
