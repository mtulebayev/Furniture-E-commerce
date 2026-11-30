# E-commerce Store — Go Microservices + React

A full-stack online store built as a set of Go microservices behind an API gateway, with a React/Redux single-page frontend, MongoDB storage and Stripe Checkout payments. Everything runs with one `docker-compose up`.

![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Checkout-635BFF?logo=stripe&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Features

- **Catalog** — products, brands, categories and types; browse by category / brand / type, full-text search, product comparison page
- **Cart & checkout** — Redux-managed cart, payment through **Stripe Checkout** with webhook confirmation
- **Auth** — registration and login with **JWT access + refresh tokens** stored in HTTP cookies, bcrypt password hashing, session tracking
- **Role-based access** — the gateway validates tokens via the auth service and enforces `user` / `admin` roles per HTTP method
- **Reviews** — users leave reviews; product ratings are recalculated in the background
- **Blog** — news / blog posts shown on the home page slider
- **Admin panel** — protected `/admin/edit` route for managing products, brands, categories, blog posts and reviews
- **Inventory** — stock tracking by product and serial number

## Architecture

```
                    ┌──────────────┐
  Browser ────────▶ │  Frontend    │  React 18 + Redux Toolkit, served by Nginx (:80)
                    └──────┬───────┘
                           │ REST
                    ┌──────▼───────┐
                    │ API Gateway  │  :8081 — reverse proxy, CORS, logging,
                    │              │  JWT validation + role checks, health checks
                    └──────┬───────┘
     ┌──────────┬──────────┼───────────┬────────────┐
┌────▼────┐ ┌───▼──────┐ ┌─▼──────┐ ┌──▼──────┐ ┌───▼─────┐
│  auth   │ │ products │ │ blogs  │ │ reviews │ │ payment │
│  :5001  │ │  :5002   │ │ :5003  │ │  :5004  │ │  :5005  │──▶ Stripe
└────┬────┘ └────┬─────┘ └───┬────┘ └────┬────┘ └────┬────┘
     └───────────┴───────────┴─────┬─────┴───────────┘
                             ┌─────▼─────┐
                             │  MongoDB  │
                             └───────────┘
```

Each service follows a layered structure: `domain` → `repository` → `usecase` → `api/http/handler`.

| Service | Port | Stack | Responsibility |
|---|---|---|---|
| `gateway-service` | 8081 | `net/http`, `httputil.ReverseProxy` | Single entry point, routing, CORS, auth & roles |
| `auth` | 5001 | `net/http`, `golang-jwt` | Register, login, logout, token refresh/validation |
| `products-service` | 5002 | Gin | Products, brands, categories, types, inventory |
| `blogs-service` | 5003 | Gin | Blog posts |
| `reviews-service` | 5004 | Gin | Reviews and product ratings |
| `payment-service` | 5005 | Gin, `stripe-go` | Stripe Checkout sessions and webhooks |
| `frontend` | 80 | React, Redux Toolkit, SCSS, Nginx | Storefront and admin UI |
| `db` | 27027 → 27017 | MongoDB | Shared database |

## Getting started

### Prerequisites

- Docker + Docker Compose
- (for local development) Go 1.23+, Node.js 16+
- A Stripe account in test mode (for payments)

### 1. Configure environment

Every service reads its config from `.env.prod` (Docker) or `.env` (local run). Copy the examples:

```bash
for s in services/*/; do cp "$s.env.prod.example" "$s.env.prod"; done
```

Then fill in at least:

| File | Variable | Description |
|---|---|---|
| `services/auth/.env.prod` | `JWT_SECRET`, `JWT_REFRESH_SECRET` | Secrets for signing tokens |
| `services/auth/.env.prod` | `EMAIL_SENDER`, `RESEND_API_KEY` | Email sending via Resend (optional) |
| `services/payment-service/.env.prod` | `STRIPE_SECRET_KEY` | Stripe secret key (`sk_test_...`) |
| `services/gateway-service/.env.prod` | `CORS_URLS` | Allowed frontend origins |

### 2. Run everything

```bash
docker-compose up --build -d
```

| What | URL |
|---|---|
| Storefront | http://localhost |
| API gateway | http://localhost:8081 |
| MongoDB | `mongodb://localhost:27027` |

Logs of a single service:

```bash
docker-compose logs -f gateway
```

### Local development (without Docker)

Each Go service has a `Makefile`:

```bash
cd services/products-service
cp .env.example .env
make run        # Linux/macOS
make run-win    # Windows
make test
```

Frontend with hot reload:

```bash
cd frontend
npm install
npm start       # http://localhost:3000
```

The frontend talks to the gateway at `http://localhost:8081/` (see `frontend/src/utils/apiURL.js`).

## API

All requests go through the gateway. The gateway strips the service prefix and forwards the rest of the path.

### Auth — `/auth/api/v1`

| Method | Path | Description |
|---|---|---|
| POST | `/register` | Create an account |
| POST | `/login` | Log in, sets `access_token` / `refresh_token` cookies |
| GET | `/logout` | Log out |
| GET | `/refresh` | Refresh the access token |
| GET | `/validate-token` | Return `user_id` and `role` for the current token |
| GET | `/health` | Health check |

### Products — `/products`

| Resource | Endpoints |
|---|---|
| Products | `GET /products`, `GET /products/:id`, `GET /products/model/:model_name`, `POST`, `PUT /:id`, `DELETE /:id` |
| Brands | `GET /brands`, `GET /brands/:id`, `GET /brands/name/:name`, `POST`, `PUT /:id`, `DELETE /:id` |
| Categories | `GET /categories`, `GET /categories/:id`, `GET /categories/name/:name`, `POST`, `PUT /:id`, `DELETE /:id` |
| Types | `GET /types`, `GET /types/:id`, `GET /types/name/:name`, `POST`, `PUT /:id`, `DELETE /:id` |
| Inventory | `GET /inventories`, `GET /inventories/:id`, `GET /inventories/product/:product_id`, `GET /inventories/product/:product_id/quantity`, `GET /inventories/serial/:serial_number`, `POST`, `PUT /:id`, `DELETE /:id` |

Example: `GET http://localhost:8081/products/products?limit=10`

### Blogs — `/blogs`

`GET /blog-posts`, `GET /blog-posts/:id`, `GET /blog-posts/title/:title`, `POST /blog-posts`, `PUT /blog-posts/:id`, `DELETE /blog-posts/:id`

### Reviews — `/reviews`

`GET /reviews`, `GET /reviews/:id`, `GET /reviews/customer/:customer_id`, `GET /reviews/product/:product_id`, `POST /reviews`, `PUT /reviews/:id`, `DELETE /reviews/:id`

### Payment — `/payment`

| Method | Path | Description |
|---|---|---|
| POST | `/create-checkout-session` | Create a Stripe Checkout session from cart items |
| POST | `/webhook` | Stripe webhook (`checkout.session.completed`) |

### Access rules

| Resource | GET | POST | PUT | DELETE |
|---|---|---|---|---|
| Products, brands, categories, types, inventory, blog posts | public | admin | admin | admin |
| Reviews | public | user | admin | admin |

## Project structure

```
.
├── docker-compose.yml
├── frontend/                 # React SPA
│   ├── src/
│   │   ├── components/       # Header, Sidebar, Cart modal, Reviews, Admin, ...
│   │   ├── pages/            # Home, Product, Category, Cart, Search, Admin, ...
│   │   ├── store/            # Redux Toolkit slices
│   │   └── utils/            # API base URL, helpers
│   ├── Dockerfile            # multi-stage: node build → nginx
│   └── nginx.conf
└── services/
    ├── gateway-service/      # API gateway
    ├── auth/                 # authentication
    ├── products-service/     # catalog + inventory
    ├── blogs-service/        # blog posts
    ├── reviews-service/      # reviews + ratings
    └── payment-service/      # Stripe
```

## Tech stack

- **Backend:** Go 1.23, Gin, `net/http`, MongoDB Go Driver, golang-jwt, bcrypt, stripe-go, godotenv
- **Frontend:** React 18, Redux Toolkit, React Router 6, SCSS, react-slick
- **Infrastructure:** Docker, Docker Compose, Nginx, MongoDB