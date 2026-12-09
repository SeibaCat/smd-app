# smd-app

Personal finance ledger: balances and spending from a CSV file.

## Run it

- `uv run ledger balance`
- `uv run ledger spending`

## Run it with Docker

1. Copy `.env.example` to `.env` and choose your own database password in it (`.env` is never committed).
2. Start everything: `docker compose up --build`
   - the page: http://localhost:8080
   - the API: http://localhost:8000/api/accounts (docs at http://localhost:8000/docs)
3. Load the CSV file into PostgreSQL, from your laptop (use the password from `.env`):
   `DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import`
4. Stop it with `docker compose down`. The data stays in the volume `pgdata`; `docker compose down -v` deletes it.
