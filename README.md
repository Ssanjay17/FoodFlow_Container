# FoodFlow — Containerized Fullstack (Podman)
 
FoodFlow is a food-delivery platform built as 8 independent Python/FastAPI
microservices behind a single API Gateway, backed by one shared MongoDB
database and a Redis instance for live delivery tracking, with a plain
HTML/JS frontend. Every component runs as its **own Podman container**,
wired together on a user-defined network by container name (DNS) instead
of `localhost`.
 
```
Frontend (localhost:3000)
      │
      ▼
API Gateway (localhost:8000)
      │
  ┌───┼─────────┬──────────┬───────────┬──────────┬──────────┬─────────────┬──────────┐
  ▼   ▼         ▼          ▼           ▼          ▼          ▼             ▼
user  restaurant order    delivery    payment    review    notification  offer
:8001 :8002     :8003     :8004       :8005      :8006     :8007         :8008
  │      │         │          │           │          │           │            │
  └──────┴─────────┴──────────┴───────────┴──────────┴───────────┴────────────┘
                 MongoDB (:27017)                Redis (:6379)
```
 
All 11 containers (9 Python services + MongoDB + Redis, plus the frontend)
sit on a single `foodflow-net` Podman network and resolve each other by
container name via Podman's built-in DNS. See
`containers/README-CONTAINERS.md` for the full architecture rationale,
manual verification steps, failure-mode table, and the path to OpenShift
packaging.
 
## Prerequisites (install once)
 
1. **Podman** — https://podman.io/docs/installation
2. **Bash** — the build/deploy/teardown scripts under `containers/` are
   bash scripts (use WSL or Git Bash on Windows).
## First-time setup
 
1. Extract this project anywhere.
2. *(Optional)* Edit `containers/env/foodflow.env` and change `JWT_SECRET`
   before using this anywhere but a lab — the checked-in value is a
   placeholder.
## Running it
 
Run all three steps from the **project root** (not `containers/`):
 
```bash
./containers/build-images.sh      # builds all 9 Python images + frontend
./containers/deploy.sh            # network → mongo → redis → 8 services → gateway → frontend
./containers/verify.sh            # health-checks everything end to end
```
 
`deploy.sh` blocks until MongoDB actually answers a ping before starting
any service, so services never come up against a database that isn't
ready yet.
 
Then open **http://localhost:3000** in your browser.
 
To stop everything:
 
```bash
./containers/teardown.sh              # keeps Mongo data
./containers/teardown.sh --purge-data # also wipes the Mongo volume
```
 
### Ports
 
| Service               | Port  |
|------------------------|------|
| Frontend               | 3000 |
| API Gateway            | 8000 |
| user-service           | 8001 |
| restaurant-service     | 8002 |
| order-service          | 8003 |
| delivery-service       | 8004 |
| payment-service        | 8005 |
| review-service         | 8006 |
| notification-service   | 8007 |
| offer-service          | 8008 |
| MongoDB                | 27017 |
| Redis                  | 6379 |
 
## Using the app
 
1. Register an account and pick a role: **customer**, **restaurant
   owner**, **delivery partner**, or **admin**.
2. As a **restaurant owner**: go to "My restaurant", create it (optionally
   with a photo), add menu items, upload/change your restaurant's photo
   any time, and see every order placed for your restaurant with the
   customer's name, delivery partner, and location.
3. As a **customer**: browse restaurants (owner-uploaded photos show on
   the cards), add items to your cart with a little fly-to-cart
   animation, enter a delivery address (or use "Use my location" /
   the automatic GPS prompt), and place your order — payment is
   processed automatically (mocked, ~95% success rate) and you can
   track status and leave a review once delivered.
4. As a **delivery partner**: register your vehicle, then see two
   tables — "Available orders" (any unassigned order, with a **Pick
   up** button to self-assign it) and "My deliveries" (your current +
   past deliveries, each with the customer's name and delivery
   location, and a **Mark delivered** button while active).
5. As an **admin**: view live order/revenue stats, manage discount
   offers, see every registered delivery partner and who's available,
   dispatch a specific (or automatic) partner to an order, and browse
   an all-orders table with customer, restaurant, delivery partner, and
   location for every order in the system.
## Troubleshooting
 
- **"Can't reach the API Gateway"** in the frontend — check that all
  containers are actually up: `podman ps --format "table {{.Names}}\t{{.Status}}"`.
- **A service container fails to start or exits immediately** — almost
  always a missing/renamed env var, or MongoDB not reachable yet. Check
  `podman logs foodflow-<service-name>`.
- **`/health/all` on the gateway times out on one service** — that
  service's container isn't on `foodflow-net`, or its name doesn't match
  what's in `containers/env/foodflow.env`. Check with
  `podman network inspect foodflow-net`.
- **`bcrypt`/`passlib` import or hashing errors** — the `bcrypt==4.0.1`
  pin didn't take because of a stale image layer; rebuild that service's
  image with `--no-cache`.
- **Port already in use** — another program (or a leftover FoodFlow
  container) is using that port. Run `./containers/teardown.sh` and
  re-deploy.
- **Mongo data missing after a rebuild** — `docker-entrypoint-initdb.d`
  only runs against a fresh (empty) volume. Run
  `./containers/teardown.sh --purge-data` then `./containers/deploy.sh`
  to force a clean re-seed.
See `containers/README-CONTAINERS.md` for the full failure-mode table and
step-by-step manual verification commands.
 
## Project layout
 
```
foodflow/
├── requirements.txt          # consolidated deps referenced by the service images
├── shared/                   # config, MongoDB connection, JWT auth (used by all services)
├── api-gateway/               # single entry point, routes to each service, port 8000
├── services/
│   ├── user-service/          # register/login/profile, port 8001
│   ├── restaurant-service/    # restaurants + menu, port 8002
│   ├── order-service/         # order lifecycle, port 8003
│   ├── delivery-service/      # partner assignment + tracking, port 8004
│   ├── payment-service/       # mocked payment gateway, port 8005
│   ├── review-service/        # ratings & reviews, port 8006
│   ├── notification-service/  # mocked email/sms/push, port 8007
│   └── offer-service/         # coupon codes, port 8008
├── frontend/
│   └── index.html             # the whole UI — no build step, no npm
├── database/
│   └── mongo_init.js          # bind-mounted into Mongo's container, runs once on a fresh volume
└── containers/
    ├── README-CONTAINERS.md   # full container architecture + verification guide
    ├── services.Containerfile # one parameterized Containerfile for all 9 Python components
    ├── frontend.Containerfile
    ├── build-images.sh
    ├── deploy.sh
    ├── teardown.sh
    ├── verify.sh
    └── env/
        └── foodflow.env       # shared env file for every service + gateway container
```
