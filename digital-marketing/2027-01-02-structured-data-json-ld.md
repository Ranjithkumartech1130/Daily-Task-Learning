# Structured Data with JSON-LD: Helping Search Engines Understand a Page

**Date:** 2027-01-02 · **Category:** Digital Marketing

## What it is
**Structured data** is machine-readable information you add to a page to say
exactly what it describes: this is a product with this price, this is an article
by this author, this is a local business open at these hours. The shared
vocabulary is **schema.org**, and the format search engines recommend is
**JSON-LD**: a `<script type="application/ld+json">` block in the HTML that does
not change what visitors see.

## Why it matters
- Search engines can show **rich results** (price, rating stars, availability,
  breadcrumbs, event dates) that take more space and often get more clicks.
- It removes guesswork: the crawler doesn't have to infer that "₹1,499" is the
  price and not a shipping fee.
- The same data helps other consumers of your pages, such as shopping surfaces
  and link previews.
- Rich results are **never guaranteed**. Structured data makes a page eligible;
  the search engine decides what to show.

## Key points
- Pick the most specific type: `Product`, `Article`, `Organization`,
  `LocalBusiness`, `Event`, `BreadcrumbList`, `JobPosting`, and so on.
- **Mark up only what is visible on the page.** Marking up reviews, prices or FAQs
  that users can't see breaks Google's guidelines and can lead to a manual action.
- Keep values in sync with the page: if the price changes, the JSON-LD must change
  too. Generate it from the same data that renders the page.
- Use full URLs, ISO 8601 dates (`2027-01-02`) and ISO currency codes (`INR`).
- Which types earn rich results changes over time (Google has cut back FAQ and
  HowTo results since 2023), so check the search engine's current documentation
  before investing in a type.
- Validate with Google's **Rich Results Test** and the **Schema Markup Validator**,
  then watch the enhancement reports in Search Console for errors.

## Example: product page
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Steel Water Bottle 1 L",
  "image": "https://shop.example.com/img/bottle-1l.jpg",
  "description": "Double-wall insulated bottle that keeps water cold for 24 hours.",
  "sku": "WB-1000",
  "brand": { "@type": "Brand", "name": "ExampleCo" },
  "offers": {
    "@type": "Offer",
    "url": "https://shop.example.com/bottle-1l",
    "price": "1499.00",
    "priceCurrency": "INR",
    "availability": "https://schema.org/InStock"
  }
}
</script>
```
Generating it from your product data keeps it accurate and always valid JSON:
```python
import json

product = {"name": "Steel Water Bottle 1 L", "sku": "WB-1000", "price": 1499,
           "in_stock": True, "url": "https://shop.example.com/bottle-1l"}

ld = {
    "@context": "https://schema.org",
    "@type": "Product",
    "name": product["name"],
    "sku": product["sku"],
    "offers": {
        "@type": "Offer",
        "url": product["url"],
        "price": f"{product['price']:.2f}",
        "priceCurrency": "INR",
        "availability": "https://schema.org/" + ("InStock" if product["in_stock"] else "OutOfStock"),
    },
}
print(f'<script type="application/ld+json">{json.dumps(ld, ensure_ascii=False)}</script>')
```

## Takeaway
Describe each page with the most specific schema.org type in JSON-LD, mark up only
what users can see, generate it from the same data as the page, and validate it.
It makes you eligible for rich results; it doesn't guarantee them.
