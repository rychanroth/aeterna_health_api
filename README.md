# Aeterna Health

A pharmacy management system built with Django. It covers inventory (product types, categories, products, batches, suppliers), point-of-sale checkout, prescriptions, patients/doctors, stock movement auditing, and reporting.

The project ships both a **server-rendered web UI** (Django templates + Tailwind) and a **REST API** (Django REST Framework), with Swagger/ReDoc documentation.

---

## Table of contents

- [Architecture](#architecture)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Environment variables](#environment-variables)
- [URLs](#urls)
- [API overview](#api-overview)
- [Roles and permissions](#roles-and-permissions)
- [Domain model and stock ledger](#domain-model-and-stock-ledger)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Docker and deployment](#docker-and-deployment)
- [Development notes](#development-notes)

---

## Architecture

The Django project (`config`) is split into three apps:

| App | Responsibility |
| --- | --- |
| `medicines.core` | Domain models, admin, migrations, `seed_dev` command, auth token signal |
| `medicines.api` | DRF serializers, viewsets, filters, permissions, REST endpoints |
| `medicines.web` | Server-rendered template views, session login, Tailwind UI |

The web layer is an **API client**: each web view calls the project's own REST API through `medicines/web/api_helper.py` using `requests` and a token stored in the Django session. Web views do not query models directly (the only model import is `Product.BaseUnit` for form choices). Because of this, the web UI needs the API to be reachable at the configured base URL.

```
Browser ──► medicines.web (sessions, templates)
                │  HTTP (requests + token)
                ▼
           medicines.api (DRF)  ──►  medicines.core (models, PostgreSQL/SQLite)
```

## Features

- **Inventory**: hierarchical categories (max depth 5, per product type), product types with prescription/expiration rules, products, suppliers, and batches.
- **Batch-based stock**: every stock movement targets a `Batch`; FEFO (first-expired-first-out) allocation is used when selling or dispensing. Batches auto-deactivate at zero quantity and reactivate when stock returns.
- **Immutable ledger**: `Sale`, `SaleItem`, and `StockMovement` records cannot be updated or deleted. Stock changes are written as movements and applied to batches atomically.
- **POS checkout**: atomic checkout with stock locking, optional explicit batch selection, prescription validation, and automatic sale/stock-movement creation.
- **Prescriptions**: pending → verified → dispensed / rejected workflow, with FEFO dispensing and an auto-created sale.
- **Reporting**: dashboard KPIs, sales summaries, top products, stock alerts (low/expiring/expired), prescription stats, and monthly revenue.
- **Role-based access**: `admin`, `pharmacist`, and `cashier` roles enforced in both the API and the template UI.
- **Docs and admin**: OpenAPI schema, Swagger UI, ReDoc, and a customized Django admin.

## Tech stack

- Python 3.11+ / Django 4.2–5.x (per `requirements.txt`)
- Django REST Framework, `django-filter`, `drf-spectacular`
- Token authentication (`rest_framework.authtoken`) and session authentication
- PostgreSQL via `DATABASE_URL` (SQLite fallback for local development)
- Tailwind CSS 4 (built with the standalone CLI via npm)
- WhiteNoise for static files, Gunicorn for serving
- Jazzmin for the admin theme

## Quick start

### 1. Prerequisites

- Python 3.11 or newer
- Node.js and npm (only needed to build Tailwind CSS)

### 2. Install and set up

```bash
python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
npm install
npm run build          # or: npm run dev  (watch mode)
```

### 3. Initialize the database

```bash
python manage.py migrate
python manage.py seed_dev
```

`seed_dev` is idempotent and creates sample data plus these accounts (password `pass123`):

| Username | Role |
| --- | --- |
| `admin` | admin (superuser) |
| `pharmacist` | pharmacist |
| `cashier` | cashier |

To wipe the database and reseed from scratch:

```bash
python manage.py seed_dev --reset
```

### 4. Run

```bash
python manage.py runserver
```

Then open <http://127.0.0.1:8000/> and sign in. The web app will call the API at `http://127.0.0.1:8000` by default, so keep the dev server running.

> For a custom API host, set `API_BASE_URL` in the environment or in settings.

## Environment variables

| Variable | Purpose | Default |
| --- | --- | --- |
| `SECRET_KEY` | Django secret key | Local development placeholder |
| `DATABASE_URL` | Database connection string (e.g. `postgres://...`) | `sqlite:///db.sqlite3` |
| `RENDER_EXTERNAL_HOSTNAME` | Enables production mode: adds host to `ALLOWED_HOSTS`, CORS, CSRF, and sets `API_BASE_URL` to `https://<host>` | unset |
| `PORT` | Gunicorn bind port (Docker entrypoint) | `10000` |
| `DJANGO_SUPERUSER_USERNAME` | If set, the entrypoint creates a superuser non-interactively | unset |
| `DJANGO_SUPERUSER_PASSWORD`, `DJANGO_SUPERUSER_EMAIL` | Credentials for the superuser creation above | unset |

`DEBUG` is enabled unless `RENDER` is present in the environment.

## URLs

| URL | Description |
| --- | --- |
| `/` | Web UI (dashboard or POS, depending on role) |
| `/login/`, `/logout/` | Session login/logout |
| `/admin/` | Django admin |
| `/api/` | REST API root |
| `/api/docs/` | Swagger UI |
| `/api/redoc/` | ReDoc |
| `/api/schema/` | OpenAPI schema |

## API overview

Authentication is token-based. Obtain a token with `POST /api/login/`, then send it as:

```
Authorization: Token <token>
```

List endpoints support pagination (`page`), search, ordering, and filters via `django-filter`.

| Resource | Endpoint | Notes |
| --- | --- | --- |
| Auth | `POST /api/login/` | Returns `token`, `user_id`, `username` |
| Users | `/api/users/` | Admin only; `GET /api/users/me/` for the current user |
| Categories | `/api/categories/` | `roots/`, `tree/?product_type=<id>`, `{id}/descendants/`, `{id}/ancestors/`, `{id}/products/`, `{id}/stock_summary/`, `POST bulk_move/` |
| Product types | `/api/product-types/` | `{id}/root_categories/`, `{id}/categories/` |
| Suppliers | `/api/suppliers/` | |
| Products | `/api/products/` | `low_stock/`, `expiring_soon/`; supports `low_stock`, `expired`, category/type filters |
| Batches | `/api/batches/` | `is_expired`, `expiring_soon`, product/supplier filters |
| Stock movements | `/api/stock-movements/` | `stock_in/`, `stock_out/`, `summary/` (read-only audit log) |
| Sales | `/api/sales/` | `today/`, `my_sales/`, `report/`, `POST checkout/` |
| Doctors | `/api/doctors/` | |
| Patients | `/api/patients/` | `with_allergies` filter |
| Prescriptions | `/api/prescriptions/` | `POST {id}/verify/`, `POST {id}/reject/`, `POST {id}/dispense/`, `pending/`, `verified/` |
| Reports | `/api/reports/` | `dashboard_summary/`, `sales_summary/`, `top_products/`, `stock_alerts/`, `prescription_stats/`, `monthly_revenue/` |

### Checkout payload example

```http
POST /api/sales/checkout/
Authorization: Token <token>
Content-Type: application/json

{
  "items": [
    { "product_id": 1, "quantity": 2, "batch_id": null }
  ],
  "payment_method": "cash",
  "prescription_id": null
}
```

`batch_id` is optional; when omitted, stock is allocated FEFO across active batches.

## Roles and permissions

| Role | Capabilities |
| --- | --- |
| `admin` | Full access, including users, suppliers, reports, edits, and admin site |
| `pharmacist` | Manage products, categories, batches, and stock; verify/dispense prescriptions; read sales |
| `cashier` | POS checkout, read products/stock, view own sales |

API permissions are defined in `medicines/api/permissions.py`; template views use the decorators in `medicines/web/decorators.py`.

## Domain model and stock ledger

- `Batch` is the unit of stock. Each batch belongs to a product and optionally a supplier, and has quantity, cost, received/expiration dates.
- `StockMovement` is the immutable ledger. Creating a movement atomically updates its batch quantity; movements cannot be edited or deleted.
- `SaleItem` creation automatically creates a `SALE` stock movement and updates the batch. Totals are recalculated on the sale.
- Selling and dispensing allocate stock by earliest expiration date (`nulls_last=True`) and lock rows with `select_for_update()` inside a transaction.
- Deleting a `Sale` or updated records is blocked at the model and admin level to preserve the audit trail.

## Project structure

```
aeterna_health_api/
├── config/                  # Django project settings, URLs, WSGI/ASGI
├── medicines/
│   ├── core/
│   │   ├── models/          # Domain models (User, Product, Batch, Sale, ...)
│   │   ├── migrations/
│   │   ├── management/commands/seed_dev.py
│   │   ├── admin.py
│   │   ├── signals.py       # Auto-creates auth tokens for new users
│   │   └── tests/
│   ├── api/
│   │   ├── serializers/
│   │   ├── views/           # DRF viewsets and custom actions
│   │   ├── filters.py
│   │   ├── permissions.py
│   │   └── urls.py
│   └── web/
│       ├── views/           # Template views (API consumers)
│       ├── decorators.py    # login/role decorators
│       ├── api_helper.py    # requests-based API client
│       └── urls.py
├── templates/               # Tailwind-rendered Django templates
├── static/css/              # Tailwind input/output CSS
├── Dockerfile
├── entrypoint.sh
├── manage.py
├── package.json
└── requirements.txt
```

## Testing

The suite uses Django's test runner and DRF's `APITestCase`, covering RBAC, checkout, stock movements, and immutable models.

```bash
python manage.py test
```

Current status: **41 tests passing**.

## Docker and deployment

Build and run:

```bash
docker build -t aeterna-health .
docker run -p 10000:10000 -e SECRET_KEY=... -e DATABASE_URL=... aeterna-health
```

The image:

1. Installs Python and Node dependencies.
2. Builds Tailwind CSS (`npm run build`).
3. Collects static files.
4. Runs migrations and `seed_dev`, optionally creates a superuser, then starts Gunicorn on `$PORT` (default `10000`).

The settings include Render-specific handling (`RENDER_EXTERNAL_HOSTNAME` enables allowed hosts, CORS, CSRF, and the production `API_BASE_URL`).

> **Deployment caution:** `entrypoint.sh` runs `seed_dev` on every start, which creates demo accounts with the password `pass123`. Remove or guard that step before running a real production deployment.

## Development notes

- **Tailwind**: use `npm run dev` for watch mode while editing templates, or `npm run build` before deployment.
- **Static files**: `collectstatic` is required for production; `staticfiles/` is generated and git-ignored.
- **Media**: uploaded images are served by Django only when `DEBUG=True`.
- **API base URL**: web views default to `http://127.0.0.1:8000`; set `API_BASE_URL` when the API lives elsewhere.
- **Migrations**: `medicines.core` owns the models, with app label `medicines`.
