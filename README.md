# Look4Less — Frontend Demo

A responsive dark-premium product price comparison frontend built with plain HTML, CSS and JavaScript.

## Run locally
1. Download and extract `look4less.zip` (or use the three source files).
2. Keep `index.html`, `styles.css`, and `script.js` in the same folder.
3. Open `index.html` in your browser. No build step or package installation is needed.

## Included
- Homepage with search, category filters and featured products
- Search results page with sorting
- Price comparison modal showing sample store offers
- Responsive mobile layout

## Important: demo data
The product names, images and prices in `script.js` are illustrative sample data. Store links lead to store homepages, not guaranteed product pages. This frontend does not fetch live prices or verify identical product variants.

## Connecting real price data
To make this a live comparison service, build a backend that:
- Retrieves product listings from permitted retailer APIs, affiliate feeds, or licensed product data providers.
- Matches exact products using brand, model/MPN/GTIN, storage/size/colour and variant attributes.
- Normalizes shipping, coupons, availability and taxes before comparing final prices.
- Stores the canonical product and source offer URL for each retailer.
- Refreshes prices and displays the last-checked time.
Do not scrape sites in ways that violate their terms or access controls. Never put private API keys in browser JavaScript.
