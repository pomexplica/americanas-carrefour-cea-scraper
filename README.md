# Americanas, Carrefour & C&A Scraper - Prices, Coupons, Cart

Americanas (with Shoptime), Carrefour and C&A without login: keyword or photo search, price and every seller, the same product across stores, public coupons tested live in a real cart, your codes checked, and a cart saver with a ready link.

**[Run it on Apify](https://apify.com/pomlabs/americanas-carrefour-cea-scraper?utm_source=github&utm_medium=readme&utm_campaign=americanas-carrefour-cea-scraper)**: no install, free credit on a new Apify account.

Read prices from **Americanas** (Shoptime included), **Carrefour** and **C&A**, three of the largest online stores in Brazil, without any login. Every coupon code is **tested live in a real cart** of the store, so you know which codes work, how much each one takes off and which one is the best for your cart.

## What it does

| Mode | Give | Get |
|---|---|---|
| `search` | a keyword, a store search link or a category link | products of each chosen store (up to 10,000 each: the store lists 2,500, above that the search is split by price ranges): price, list price, Pix price, discount, seller, installment plans, variants, photos, barcode, description, specifications, breadcrumb, promotions; optional rating and delivery for your postal code |
| `image` | a product photo | the product recognized by AI and the same search |
| `product` | a product link or `store:sku` | the full product sheet, every seller, variants, **rating and latest reviews**, **delivery and pickup options for your postal code (CEP)** and the **same product in the other stores** (matched by barcode/EAN) |
| `coupons` | the stores | public coupon codes that are **active now**, each tested in a real cart, with the discount on the test cart |
| `check` | your codes and (optionally) your cart links | for each code: valid with the discount, active but not for this cart, expired, or not found |
| `cart` | product links or a cart link | the cheapest seller of each item, **every public code tested on your cart**, the best coupon, your total, the new total, the saving, a ready cart link (on Americanas it opens with the coupon already applied) and **the same cart in the other stores** with their best coupon |

## Filters and options

- `sortBy`: relevance, lowest or highest price, best sellers, newest, biggest discount, name.
- `category`: search inside a category (or list it with no keyword); a category page link works too.
- `onSaleOnly`, `minPrice`, `maxPrice`, `brands`, `minInterestFreeInstallments`, `includeUnavailable`, `maxPages`.
- `postalCode`: delivery and pickup options with price and time for each product.
- `includeReviews` and `maxReviews`: rating, review count, rating breakdown and the latest reviews (Americanas and C&A; Carrefour shows no product reviews).
- `details: false` for lighter search rows.
- `sortBy: bestRated` orders by the store's review rating.
- `aiDescription` and `aiAttributes`: clean description in Portuguese and English, and attributes (brand, model, color, size, voltage...) read by AI.
- Every product also has `pricePerUnit` (when sold by m², kg...), `warranty` and `itemCondition`.

## Monitoring and alerts

- `incrementalMode` (with an optional `stateKey`) for scheduled runs: each product comes with `changeType` (NEW, UPDATED), `firstSeenAt`, `lastSeenAt` and `changedFields` with the old and new value. Unchanged products are not delivered and not charged (`emitUnchanged` delivers them free); `emitExpired` adds the products that disappeared. `ignoreFieldsForChanges` skips fields such as `availableQuantity`.
- Alerts at the end of the run on Slack, Discord or Telegram (`notifyOnlyChanges`, `notificationLimit`), a JSON webhook (`webhookUrl`), or results sent to Notion, Todoist and other apps through an MCP connector (`outputConnector`, `deliverTarget`).

## Example input

```json
{"mode": "cart", "queries": ["https://www.americanas.com.br/notebook-lenovo-ideapad-slim-3.../p", "https://www.cea.com.br/calca-jeans-wide-leg.../p x2"]}
```

## Example output (cart)

```json
{"type": "cart", "store": "americanas", "yourTotal": 3599.0, "bestCoupon": {"code": "12DO12", "discount": 250.0}, "newTotal": 3349.0, "saving": 250.0,
 "cartLink": "https://www.americanas.com.br/checkout/?orderFormId=...#/cart", "cartLinkHasCoupon": true,
 "otherStores": [{"store": "carrefour", "total": 3599.0, "bestCoupon": null, "newTotal": 3599.0}]}
```

Coupon status values: `valid` (takes money off this cart), `not_eligible` / `active` (the code exists but the cart does not meet its rule: minimum value, category or seller), `expired`, `not_found`.

## Notes

- Prices are in Brazilian reais (R$), as the store shows them to a visitor without login. Totals come from the store cart itself, so automatic promotions are included.
- The cart link adds the items to the visitor's own cart in the store; nothing is bought.
- Keywords and product titles are in Portuguese.

## Pricing

Pay per event: each product, coupon, cart or photo row is one event. Failed lookups are not charged.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~americanas-carrefour-cea-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["air fryer"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/americanas-carrefour-cea-scraper").call(run_input={"queries": ["air fryer"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add americanas-carrefour-cea-scraper "https://mcp.apify.com?tools=pomlabs/americanas-carrefour-cea-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=americanas-carrefour-cea-scraper)
