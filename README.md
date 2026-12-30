# منتخب مصنوعات

An Urdu storefront built from [Gearshelf Starter](https://github.com/Gearshelf/starter). Product pages, category filters,
search and buy buttons are generated from `data/products.json`; GitHub Actions builds the site for GitHub Pages.

## Publish

In **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**. Push changes to `main` to
publish at `https://saeed4art.github.io/affiliate-product/`.

## Add products

Edit `data/products.json` to update the eight sample products. Replace each `example.com` URL with your own store or
affiliate link before sharing the site. Each product needs a title and at least one link:

```json
{
  "title": "مصنوعات کا نام",
  "summary": "مختصر تفصیل",
  "price": 3500,
  "category": "electronics",
  "icon": "🎧",
  "links": {
    "other": "https://your-store.example/product"
  },
  "labels": {
    "other": "ابھی خریدیں"
  }
}
```

Available categories and store details are in `data/store.json`. Product images can be added to `public/images/`; use
photos you own or have permission to use. Set links to the appropriate `amazon`, `flipkart` or `other` merchant.
The contact form opens the visitor's email app and addresses messages to `mutvasaeed@gmail.com`.

## Local development

```sh
npm install
npm run dev
npm run verify
```

The starter is licensed under MIT; see [LICENSE](LICENSE).
