# Quote Align

Quote Align handles the quoting round for a procurement team by email. A buyer emails a request for quotation (RFQ), the system sends it to suppliers, reads the quotes that come back, and emails the buyer the top three with an Excel comparison.

The source code is private. This page describes how it works.

![Results for one RFQ: the top three quotes and why the others were not ranked](screenshots/results.png)

All companies, people and prices in the screenshots are made up.

## How it works

```mermaid
flowchart TD
    A["Buyer emails an RFQ with its file"] --> B["AI reads the RFQ into a fixed form"]
    B --> C["Buyer gets a summary and replies YES"]
    C --> D["Each supplier gets a separate email with its own reply address"]
    D --> E["Suppliers reply with PDF, Excel, Word, photo or plain text"]
    E --> F["AI reads each quote into a fixed form"]
    F --> G["At the deadline, code recalculates totals and ranks the quotes"]
    G --> H["Buyer gets the top three and an Excel comparison"]
```

The AI is only used to read. It does not send email, choose suppliers, rank quotes or produce the totals. Those are done by ordinary code with tests, so the same quotes always give the same result.

A quote is left out of the ranking, with the reason shown, when it is late, offers the wrong specification or uses a different unit from the RFQ. A supplier never sees another supplier's name, price or address.

There is also a web dashboard for starting an RFQ, following replies and managing the supplier list.

![Overview of recent RFQs](screenshots/overview.png)

![List of RFQs](screenshots/rfqs.png)

## Built with

Python 3.12, FastAPI, PostgreSQL 16, SQLAlchemy, DBOS for the long-running steps, the Claude API with structured outputs, Mailgun for email, Jinja, htmx and Tailwind for the dashboard, Docker Compose and Caddy on AWS.

## How far it has been tested

- The code has more than 1,200 automated tests. They use saved AI answers and a fake email client.
- The full email flow was last run from start to finish on a test server in September 2026. The dashboard was added after that.
- No client is using it yet. Another full live run is required before the first one.

[Back to my profile](https://github.com/MohammadSameerKhan)
