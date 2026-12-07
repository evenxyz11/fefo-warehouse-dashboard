# FEFO Warehouse Dashboard (Concept Project)

A multi-warehouse inventory dashboard that applies First-Expired, First-Out (FEFO) logic to reduce expiry waste.
Single-file front-end prototype: open `index.html` in a browser.

**Disclaimer:** concept project with fictional demo data, inspired by a food and beverage manufacturer. It is not affiliated with, or based on real data from, any company.

## Features
- Overview with KPI cards, near-expiry alert, and stock distribution across 4 warehouses
- FEFO assistant: enter a product and quantity, and stock is allocated from the earliest-expiring batches across warehouses
- Stock movement ledger: inbound, outbound, transfer, and adjustment, with reference number and staff in charge
- Searchable and filterable inventory table
- Schema comparison: legacy single product table vs a relational design

## Data model (8 tables)
`CATEGORY`, `PRODUCT`, `SUPPLIER`, `WAREHOUSE`, `STAFF`, `BATCH`, `INVENTORY`, `STOCK_MOVEMENT`

## Tech
HTML, vanilla JavaScript, Tailwind CSS (CDN). Data lives in an in-memory JavaScript object.

## Known limitations
- No backend: changes reset when the page reloads
- Adjustment movements are recorded but do not change stock yet
- Outbound movements do not check that enough stock is available
- New movements always reference inventory record 501
- The "today" date is fixed at 2026-09-09 for the demo

## Author
Ferdinand Marudut Tua Pane
