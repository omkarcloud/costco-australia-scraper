# 🚀 Costco Australia Scraper

Costco Australia Scraper is a **free and open-source** scraper that gets you **unlimited** detailed Costco Australia data for free.

## ✨ What Can I Get?

- 🛒 **Full details of 6,000+ products** — price, discount & sale dates, stock level, ratings & reviews, barcodes, specs, images & variants
- 🔥 **400+ Hot Buys, plus new arrivals & last-chance deals** — savings, discount %, end dates, ratings and stock for every deal
- 📂 **All 28 departments & 1,300+ categories** — the full category tree with codes and links, plus every product in any category
- ⛽ **All 15 Costco warehouses** — address, phone, opening & holiday hours, services and fuel prices (E10, Unleaded 91, Premium 98, Diesel)

## 🛒 Example: A Full Costco Australia Product

```json
{
  "code": "240974",
  "name": "Apple AirPods Pro 3",
  "link": "https://www.costco.com.au/Electronics/Audio/AirPods/AirPods-Pro-3/Apple-AirPods-Pro-3/p/240974",
  "brand": "Apple",
  "barcodes": ["195950754483"],
  "image": "https://www.costco.com.au/medias/sys_master/images/h8b/h06/381453774323742.jpg",
  "pricing": {
    "price": 289.99, "regular_price": 389.99, "discount_amount": 100, "discount_percent": 25.6,
    "discount_ends_at": "2026-12-02T12:59:59Z", "currency": "AUD"
  },
  "rating": { "average": 4.8, "review_count": 112, "distribution": { "5": 99, "4": 11, "3": 1, "2": 0, "1": 1 } },
  "stock": { "status": "in_stock", "is_in_stock": true, "level": 662 },
  "badges": ["Hot Buy", "Trade In Available"],
  "is_shipping_included": true,
  "category": { "code": "cos_21.9.10", "name": "AirPods Pro 3" },
  "specifications": [
    { "name": "Headphones type", "value": "AirPods Pro 3" },
    { "name": "Headphones use", "value": "In Ear" }
  ],
  "promotions": [
    { "description": "Trade-in your old device and receive from $20 as a Costco Shop Card*", "ends_at": "2029-11-20T12:59:00Z" }
  ],
  "order_limits": { "min_quantity": 1, "max_quantity": 825 }
}
```

*Trimmed for readability.*

## 🚀 Unlimited Free Costco Australia Data — Get It in 60 Seconds

1️⃣ Clone and install:
```bash
git clone https://github.com/omkarcloud/costco-australia-scraper
cd costco-australia-scraper
python -m pip install -r requirements.txt
```

2️⃣ Start the API:
```bash
python run.py
```

3️⃣ Get your first data:
```bash
curl "http://localhost:8000/products/details?product=240974"
```

```json
{
  "code": "240974",
  "name": "Apple AirPods Pro 3",
  "link": "https://www.costco.com.au/Electronics/Audio/AirPods/AirPods-Pro-3/Apple-AirPods-Pro-3/p/240974",
  "brand": "Apple",
  "barcodes": ["195950754483"],
  "pricing": {
    "price": 289.99,
    "regular_price": 389.99,
    "discount_percent": 25.6,
    "discount_ends_at": "2026-12-02T12:59:59Z",
    "currency": "AUD"
  },
  "rating": { "average": 4.8, "review_count": 112, "recommended_count": 27 },
  "stock": { "status": "in_stock", "is_in_stock": true, "level": 654 },
  "badges": ["Hot Buy", "Trade In Available"],
  "category": { "code": "cos_21.9.10", "name": "AirPods Pro 3" }
}
```

All 10 endpoints are now live at `http://localhost:8000`.

## 📚 Endpoints

10 endpoints cover everything you need.

| Endpoint | Path | Returns |
|---|---|---|
| Product Details | `/products/details` | The whole product in one call: price, stock, ratings, specs |
| Search Suggestions | `/products/suggestions` | What Costco's own search box suggests as you type |
| Search Products | `/products/search` | Any product by keyword, with brand and facet filters |
| Bulk Products | `/products/bulk` | Up to 30 products in one call, members-only prices included |
| Product Reviews | `/products/reviews` | Every review with pros, cons, photos and rating stats |
| Deals | `/deals/list` | Hot Buys, new arrivals and last-chance deals with savings |
| Categories / Category Products | `/categories/list`, `/categories/products` | The full category tree and every product in any category |
| Warehouses / Warehouse Details | `/stores/list`, `/stores/details` | All 15 warehouses with hours, services and fuel prices |


## 🔍 Exploring Parameters

The same API is hosted on Omkar Cloud, and its playground is the easiest place to try parameters and see raw responses. Once a request looks right, run it locally for **unlimited free** data.

1. [Try the endpoints in the playground](https://www.omkar.cloud/tools/costco-australia-scraper/playground?utm_source=github&utm_medium=readme&utm_campaign=costco-australia-scraper&utm_content=exploring-parameters). Every parameter is pre-filled, so you see real data in one click. No sign-up needed.
2. [Sign up free](https://www.omkar.cloud/auth/sign-up?redirect=/tools/costco-australia-scraper/playground&utm_source=github&utm_medium=readme&utm_campaign=costco-australia-scraper&utm_content=exploring-parameters-sign-up) for 1,000 calls every month, no credit card.
3. Open the **Code** tab, copy the code, replace `https://costco-australia-scraper.omkar.cloud` with `http://localhost:8000` and drop the `API-Key` header. It now runs against your local API.

```python
import requests

# copied from the playground, host swapped for the local API
response = requests.get(
    "http://localhost:8000/products/details",
    params={"product": "240974"},
)
print(response.json())
```

## 💬 Have Questions? We Have Answers.

You're a developer — we know how hard completing a project can be. So we offer full support: just message us and we'll reply ✅ with a solution within 1 working day.

[![Message Us on WhatsApp about Costco Australia Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/whatsapp-us.png)](https://www.omkar.cloud/l/costco-australia-scraper-github-whatsapp)

[![Ask Us by Email about Costco Australia Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/ask-on-email.png)](mailto:happy.to.help@omkar.cloud?subject=Help%20with%20Costco%20Australia%20Scraper%20API&body=I%20need%20help%20using%20the%20Costco%20Australia%20Scraper%20API.)

## ⚡ Popular Scrapers by Omkar Cloud

- [**Google Maps Scraper (3,100+ GitHub Stars)**](https://github.com/omkarcloud/google-maps-scraper) — type "dentists in New York", get every business as a ready-to-call lead list: phones, emails, websites & reviews. Up to 100K free leads/month.
- [**G2 Scraper**](https://www.omkar.cloud/tools/g2-scraper) — G2 product details, ratings & AI-found contacts
- [**Website Email Contact Scraper**](https://www.omkar.cloud/tools/website-email-contact-scraper) — emails, phones & socials from any website
- [**AliExpress Scraper**](https://www.omkar.cloud/tools/aliexpress-scraper-api) — live product details, SKU variants, stock & shipping
- [**Booking Scraper**](https://www.omkar.cloud/tools/booking-scraper) — Booking.com hotels: prices, ratings, rooms & amenities
- [**Etsy Scraper**](https://www.omkar.cloud/tools/etsy-scraper) — Etsy products: prices, discounts, shops & variations

## ⭐ Love It? [Star It ⭐!](https://github.com/omkarcloud/costco-australia-scraper)

Star the repo ⭐ and become my star hero!

It's just 1 click, but it means the world to me.

[![Star us on GitHub](https://raw.githubusercontent.com/omkarcloud/google-maps-scraper/master/screenshots/star-us.png)](https://github.com/omkarcloud/costco-australia-scraper)
