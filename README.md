# merp

A mini ERP for small and medium businesses that big ERP software is too large,
too costly or too slow to set up for.

> **Status:** early development. The features below are the v1 scope being built now.

## Features (v1)

- **Materials and stock:** a full stock history, weighted average cost, low-stock alerts
- **Products:** built from materials, with cost and margin worked out automatically
- **Orders and invoices:** creating an order deducts its materials from stock; invoices download as PDFs
- **Multi-tenant:** each company's data is kept separate by PostgreSQL row-level security
- **WhatsApp assistant:** ask "stock arabica" or "margin house blend" from your phone

## Coming later

- **Purchasing:** suppliers, purchase orders, receiving stock
- **Accounting:** payments, receivables and payables, a simple ledger
- **Custom workflows:** your own rules and automations ("when X happens, do Y")

## Tech stack

FastAPI · PostgreSQL · SQLAlchemy · Celery + Redis · Next.js · Baileys (WhatsApp)

## License

[MIT](LICENSE)
