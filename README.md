# Cesta Clara

> Grocery price comparison and smarter shopping lists · Personal software project

Compare Spanish supermarket products and prices per unit, and estimate the cost of a shopping basket. **Published as a project example, not a public service or production application.** No personal shopping lists, databases or private deployment addresses are included.

## Features

- Search products and add them to a persistent shopping list.
- Select supermarkets, adjust quantities and mark items purchased.
- Prioritize comparable prices per kilogram, litre or unit; fall back to package price when unit data is unavailable.
- Display sources and retrieval dates, and refresh prices.
- Flag daily price drops when matched to promotion data.
- Compare a single-store basket or split it across stores, showing item coverage.

**Results are estimates.** Search results may differ by brand and package format. Totals multiply selected package prices by list quantities; they do not necessarily compare identical total weight or include travel costs.

## Architecture

| Service | Technology | Role |
|---|---|---|
| `web` | Nginx + HTML/CSS/JavaScript | Interface and `/api/` proxy |
| `api` | Python 3.13 + FastAPI | List, search and comparison |
| `db` | PostgreSQL 17 | Persistence |
| Adapter | `grocery-cli` | Catalog retrieval |

The API and PostgreSQL do not publish ports. The web service binds to `127.0.0.1:8081` only.

## Run locally

Requires Docker, Docker Compose and Internet access.

```bash
git clone https://github.com/albertomx2/cesta-clara.git
cd cesta-clara
cp .env.example .env
```

Edit `.env` with a long, unique password. Use alphanumeric characters in this version to avoid PostgreSQL URL encoding issues.

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
curl http://localhost:8081/api/health
```

Open [http://localhost:8081](http://localhost:8081). For diagnostics use `docker compose logs --tail=50 api`. Changing `.env` does not reset a previously initialized database password; do not delete a populated volume to resolve this.

## Data sources and promotions

The adapter uses [grocery-cli](https://github.com/jgalea/grocery-cli), licensed under MIT and pinned to commit `a5c96f8e1f0f5e33d1c6cc4c89bc498d1c56dd1b` in the Dockerfile.

The code covers Mercadona, Carrefour, Lidl, Aldi, DIA and Alcampo. Availability depends on catalog access and protections and may change. Carrefour uses open data; DIA has a fallback using the daily [CholloSúper](https://chollosuper.com/datos) dataset, with attribution under CC BY 4.0.

Price drops are matched by store, price and name similarity; errors are possible, and coupons, two-for-one offers, loyalty cards and all promotions are not necessarily covered. Mercadona uses the Barcelona warehouse, Aldi the mainland region, and some open data refers to Granollers. These are adapter defaults, not visitor locations.

Always verify product, format, stock and price in the store. Search caching lasts five minutes; price-drop caching lasts one hour. No verified nutritional information is provided.

## Data and backups

The list is stored in `compra_db`. Export it with:

```bash
docker compose exec -T db pg_dump -U compra compra | gzip > compra-backup.sql.gz
```

Check that the archive can be decompressed:

```bash
gzip -t compra-backup.sql.gz
```

A successful gzip check is not sufficient to establish that the database can be restored. From a dedicated test installation (not the live database), create a fresh database and restore the dump into it:

```bash
docker compose exec -T db createdb -U compra compra_restore_check
gzip -dc compra-backup.sql.gz | docker compose exec -T db psql -v ON_ERROR_STOP=1 -U compra -d compra_restore_check
docker compose exec -T db psql -U compra -d compra_restore_check -c '\dt'
```

Use a new test database name if `compra_restore_check` already exists. Inspect the restored tables and representative records before relying on the backup. Do not connect the running application to this test database. These commands illustrate a restore-check procedure; they have not been executed against your backup.

Keep configuration and `.env` privately off-server and verify restoration. Git excludes backups and secrets. **`docker compose down -v` deletes data**; `docker compose down` preserves it.

Startup creates/adapts tables and deletes legacy tables named `shopping_items`, `prices` and `products`. Use a dedicated database and back up before updating an older version.

## Security and publication scope

This version **has no login or per-user lists**: every visitor can read and modify the shared list. Do not expose it to the Internet with real data before adding access control. HTTPS is not a substitute for authentication.

No private demo or automatic deployment is linked. Searches query external services. Never commit `.env`, dumps, logs containing personal data or private addresses. See [SECURITY.md](SECURITY.md).

## Development

```bash
python -m unittest discover -s tests -v
python -m compileall -q backend/app.py
node --check frontend/app.js
docker compose config --quiet
```

Tests cover comparison functions, not availability or accuracy across every catalog. See [CONTRIBUTING.md](CONTRIBUTING.md).

Next steps: authentication, independent lists, configurable location, stricter product equivalence, promotion coverage and integration testing.

## Licensing

The original code has no declared reuse license yet. A public repository does not automatically grant an open-source license. Adapter, dataset and image licenses are independent.
