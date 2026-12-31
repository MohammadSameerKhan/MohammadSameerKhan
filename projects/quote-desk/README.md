# Quote Desk

Quote Desk helps a supplier answer requests for quotation (RFQs). It reads the buyer's email, matches the requested items against the supplier's inventory, and drafts a priced quote. A manager checks it and approves it, and the buyer receives it as a PDF.

The source code is private. This page describes how it works.

![A drafted quote with lines flagged for the manager to check](screenshots/review.png)

All companies, people and prices in the screenshots are made up.

## How it works

```mermaid
flowchart TD
    A["Buyer emails an RFQ to the supplier's quoting address"] --> B["AI reads the requested lines and suggests matching items"]
    B --> C["Code takes price and stock from the inventory"]
    C --> D["Draft quote is created"]
    D --> E["Manager gets an email"]
    E --> F{"Any flagged lines?"}
    F -- Yes --> G["Manager fixes them in the dashboard"]
    G --> H["Manager approves"]
    F -- No --> H
    H --> I["Buyer receives the quote as a PDF"]
```

Prices, stock and totals always come from the inventory, never from the AI. A line is flagged when something needs a person, such as short stock, an unsure match or a unit that doesn't match. A quote with a flagged line cannot be approved.

Several suppliers can use the same system. Each one's data is separated in the database with PostgreSQL row level security.

![Overview](screenshots/overview.png)

![Inventory](screenshots/inventory.png)

## Built with

Python 3.12, FastAPI, PostgreSQL 16, SQLAlchemy, the Claude API, Mailgun for email, WeasyPrint for PDFs, Jinja, htmx and Tailwind for the dashboard, Docker Compose and Caddy.

## How far it has been tested

- The code has more than 800 automated tests.
- The full flow has been run on a live server using test inboxes only (as of November 2026). No real buyer has received a quote from it.
- Forwarding a buyer's reply back to the manager has not been tried on the live server yet.

[Back to my profile](https://github.com/MohammadSameerKhan)
