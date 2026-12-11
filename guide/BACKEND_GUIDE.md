# Pâtisserie Maison – A friendly tour of the backend

Imagine we're sitting together with `patisserie-api/` open in VS Code. We'll walk through it from the outside in: first the big idea, then one request travelling through the code, then every folder, and finally how the **admin** side works in real life.

---

## 1. The big idea: the backend is a pâtisserie

An Express API works a lot like a real shop:

| In the shop | In the code | Folder |
|---|---|---|
| Opening the shop in the morning | `server.js` connects to MongoDB and starts listening on port 3000 | `src/server.js` |
| The entrance with the security guard | `app.js` runs every request through the same checks (security headers, allowed origin, logging, JSON reading) | `src/app.js` |
| The menu: what you can ask for | **Routes**: "GET /health", later "GET /products", "POST /cart/items"… | `src/routes/` |
| The waiter who takes your order and brings back the plate | **Controllers**: read the request, call the kitchen, send the response | `src/controllers/` |
| The kitchen, where the real work happens | **Services**: the business logic (compute totals, check stock, move order statuses) | `src/services/` |
| The recipe book with strict rules, plus the pantry | **Models** (Mongoose) describe and validate the data; **MongoDB** stores it | `src/models/` |
| The manager who handles every problem the same way | **Error handler**: every error leaves in the same JSON shape | `src/middlewares/` |

The spec calls this **layered architecture**: `route → controller → service → model`. Each layer does one job:
- A route never talks to the database.
- A model never knows about HTTP.

That's what makes the code easy to read and to test.

---

## 2. Follow one request: `GET /api/v1/health`

Open Postman and send `GET {{baseUrl}}/health`. Here's what happens, file by file:

```
Postman
  │  GET http://localhost:3000/api/v1/health
  ▼
src/server.js          the server is listening on port 3000
  ▼
src/app.js             helmet → cors → morgan → express.json → cookieParser
  │                    app.use('/api/v1', routes)
  ▼
src/routes/index.js    router.use('/health', healthRoutes)
  ▼
src/routes/health.routes.js        router.get('/', health)
  ▼
src/controllers/health.controller.js
  │   const report = getHealth();
  │   res.status(report.status === 'ok' ? 200 : 503).json(report);
  ▼
src/services/health.service.js     asks src/config/db.js "is MongoDB connected?"
  ▼
Response 200 { "status": "ok", "database": "connected", "uptimeSeconds": 12, ... }
```

If you send `GET /api/v1/banana` instead, no route matches. The request falls through to `notFound`, and then `errorHandler` replies:
```json
{ "status": 404, "code": "NOT_FOUND", "message": "Route GET /api/v1/banana not found" }
```
Every future endpoint (products, cart, orders, admin) follows exactly this path. Only the files in the middle change.

---

## 3. The folder tour

```
patisserie-api/
├── package.json        the project's ID card: dependencies + scripts (npm run dev, seed, test)
├── .env.example        template for the settings (copied to .env, which is never committed)
├── README.md           how to run it
├── src/                the application itself
│   ├── server.js       starts everything
│   ├── app.js          builds the Express app (middleware order)
│   ├── config/         settings and the database connection
│   ├── models/         data shapes and rules (Mongoose)
│   ├── routes/         URLs → controllers
│   ├── controllers/    HTTP in / HTTP out
│   ├── services/       business logic
│   ├── middlewares/    functions that run between request and response
│   ├── utils/          small reusable helpers
│   └── docs/swagger.yaml   API documentation shown at /api/docs
├── scripts/            seed.js + seedData.js (demo data)
├── tests/              automated tests (Jest + Supertest)
├── uploads/            product images (phase 5)
└── docs/postman/       the Postman collection + environment
```

### `package.json`: the scripts you'll use
| Command | What it does |
|---|---|
| `npm install` | downloads every library listed in `dependencies` into `node_modules/` |
| `npm run dev` | starts the API with **nodemon**, which restarts it automatically every time you save a file |
| `npm start` | starts it without auto-restart (like in production) |
| `npm run seed` | empties the database and fills it with demo data |
| `npm test` | runs all the automated tests |

### `src/config/`: settings
- **`env.js`** reads `.env` and checks every value with **Zod** (is `PORT` a number? is `MONGODB_URI` a real URL?). If something is wrong, the app refuses to start and tells you which setting is wrong. That's better than crashing later for a mysterious reason.
- **`db.js`** has `connectDB()`, `disconnectDB()` and `isDbConnected()`, a thin wrapper around Mongoose.
- **`constants.js`** holds the fixed values of the business, all in one place: `CURRENCY = 'TND'`, `MILLIMES_PER_DINAR = 1000`, the roles (`customer`, `admin`), product units (`piece`, `box`, `kg`), occasions (`ramadan`, `aid`, `mouled`, `wedding`), order statuses, the 24 governorates, and the +216 phone format.

### `src/models/`: the recipe book
A **Mongoose model** says what a document looks like and refuses bad data *before* it reaches MongoDB.

| Model | What it stores | Rules worth knowing |
|---|---|---|
| `User.js` | customers **and** admins (same collection, different `role`) | email is unique and lowercase; the password is hashed with bcrypt (12 rounds) automatically before saving; `passwordHash` is never sent back by the API; phone is `+216` + 8 digits |
| `address.schema.js` | a Tunisian address (embedded inside users and orders) | governorate must be one of the 24; postal code has 4 digits |
| `Category.js` | e.g. "Baklawa & fruits secs" | the slug (`baklawa-fruits-secs`) is built automatically from the name |
| `Product.js` | e.g. Baklawa aux pistaches, 89.000 DT/kg | `priceMillimes` is a whole number and a multiple of 100; `unit` is piece/box/kg (a box needs `weightGrams`); `occasions` tags; `isActive` hides a product (Zlabia outside Ramadan) |
| `Cart.js` | the basket | belongs to **either** a logged-in user **or** a guest (`guestId`), never both; guest carts are deleted automatically after 30 days of inactivity (a MongoDB TTL index) |
| `Order.js` | a placed order | keeps a **snapshot** of name and price at purchase time, so changing a price tomorrow doesn't change old orders; `totalMillimes` must equal the sum of the items; statuses can only move forward (`ORDER_TRANSITIONS`) |
| `Payment.js` | one payment attempt | provider `stripe` or `mock`, amount in millimes, currency `tnd`; **never** card numbers |
| `Counter.js` | internal counter | produces order numbers `PAT-2026-000001`, `PAT-2026-000002`… without duplicates, even if two orders arrive at the same moment |

Example of a product as it sits in MongoDB:
```json
{
  "name": "Baklawa aux pistaches",
  "slug": "baklawa-aux-pistaches",
  "unit": "kg",
  "priceMillimes": 89000,
  "stock": 20,
  "occasions": ["aid", "wedding"],
  "isActive": true
}
```

### Money: why millimes?
The dinar has **3** decimals. Computers are bad at decimals (`0.1 + 0.2 = 0.30000000000000004`), so we store **whole numbers of millimes**:
- 18.500 DT is stored as `18500`
- 89.000 DT is stored as `89000`

`src/utils/money.js` converts and formats: `formatTND(18500)` gives `"18.500 DT"`. Golden rule: **the server always recomputes totals from the database. A price sent by the browser is never trusted.**

### `src/routes/`, `src/controllers/`, `src/services/`
Right now there's only `health` in each one, because phase 3 is the foundation. `routes/index.js` is the main menu that mounts each resource:
```js
router.use('/health', healthRoutes);
// phase 4: router.use('/auth', authRoutes);
// phase 5: router.use('/products', productRoutes); router.use('/admin', adminRoutes); ...
```

### `src/middlewares/`
A **middleware** is a function `(req, res, next)` that runs *between* the request arriving and the response leaving. It can let the request continue (`next()`), stop it, or pass an error (`next(err)`).
- **`notFound.js`**: "no route matched", so it produces a 404 error.
- **`errorHandler.js`**: the single place that turns *any* error into the same shape:
  ```json
  { "status": 422, "code": "VALIDATION_ERROR", "message": "Invalid input", "details": [ ... ] }
  ```
  It knows Mongoose validation errors (422), invalid IDs (400), duplicates like "email already exists" (409), broken JSON (400) and too-large bodies (413). In production it never shows the technical stack trace.

Third-party middlewares in `app.js`:
- **helmet** adds security headers.
- **cors** lets only the Angular app at `http://localhost:4200` call the API.
- **morgan** prints one line per request in the terminal.
- **express.json** reads JSON bodies.
- **cookie-parser** reads cookies.

### `src/utils/`
| File | What it does |
|---|---|
| `AppError.js` | lets any layer write `throw new AppError(404, 'PRODUCT_NOT_FOUND', 'Product not found')` |
| `asyncHandler.js` | wraps async controllers so a failed `await` goes to the error handler instead of crashing the server |
| `money.js` | TND helpers |
| `slugify.js` | `"Kaak warka"` becomes `"kaak-warka"` |
| `orderNumber.js` | builds the next `PAT-YYYY-000123` order number |

### `scripts/`: demo data
`npm run seed` uses `seedData.js` to create:
- 1 admin and 2 customers (Tunis, Sfax)
- 4 categories and 20 traditional products
- 3 orders (delivered, preparing, pending) and 2 payments

It's safe to run again whenever you want a clean database. It checks the admin password **before** deleting anything.

### `tests/`
- **Jest** runs the tests. **Supertest** sends fake HTTP requests to the app (like Postman, but automatic).
- **mongodb-memory-server** starts a temporary MongoDB in memory, so tests never touch your real data.
- 27 tests check models, money, seed, health, errors, CORS and Swagger.

---

## 4. The phases: what's built and what's coming

| Phase | Content | New folders/files you'll see |
|---|---|---|
| **3 ✅** | foundation: config, DB, models, errors, `/health`, seed, tests | everything above |
| 4 | **auth**: register, login, refresh, logout; `authenticate` + `authorize('admin')`; admin creates admins | `routes/auth.routes.js`, `services/auth.service.js`, `middlewares/authenticate.js`, `authorize.js`, `validate.js` |
| 5 | **catalogue + back-office**: products/categories with search, filters (`?occasion=ramadan`), pagination; admin CRUD with image upload | `routes/products…`, `routes/admin…`, upload middleware |
| 6 | **cart**: guest cart (cookie), customer cart, merge on login | `routes/cart…`, `services/cart.service.js` |
| 7 | **checkout + payment + orders**: Stripe test mode in TND (or mock), signed webhook, stock decrement, order statuses, admin order management | `routes/checkout…`, `routes/orders…`, `services/payment/…` |
| 8 | **hardening**: rate limiting, NoSQL-injection protection, full Swagger, final tests | security middlewares |

---

## 5. The admin side in real life

### Who is the admin?
The owner, or an employee, of the pâtisserie. Technically, an admin is just a **User with `role: 'admin'`**: same collection, same login. The role is what changes what they can do.
- The **first** admin is created by `npm run seed` (`admin@patisserie.tn`, password from `SEED_ADMIN_PASSWORD` in `.env`).
- Nobody can *register* as admin. Only an existing admin can create another one (`POST /admin/admins`, phase 4). An admin can't delete themselves, so the shop is never left without one.

### How the API knows "this is the admin" (phase 4)
1. The admin logs in with `POST /auth/login`, sending email + password.
2. The server checks the password with bcrypt and returns an **access token** (a JWT, valid for 15 minutes). The token contains `{ userId, role: 'admin' }` and is signed with a secret, so nobody can edit it.
3. Every admin request sends that token in the header `Authorization: Bearer <token>`. In Postman, the login request saves it into `{{token}}` automatically.
4. Admin routes are guarded by a **middleware chain**:
   ```js
   // preview of phase 4/7 code
   router.patch('/admin/orders/:id/status',
     authenticate,          // is there a valid token?        → no: 401 Unauthorized
     authorize('admin'),    // is the role admin?             → no: 403 Forbidden
     validate(statusSchema),// is the body correct?           → no: 422 Validation error
     orderController.updateStatus);  // only now does the work happen
   ```
   A customer trying this URL gets **403** before the controller even runs.

### A day at the pâtisserie, seen through the API

**Morning: update the shop window** (phase 5)
- New product for the Aïd: `POST /admin/products` with name, category, `unit: "box"`, `weightGrams: 500`, `priceMillimes: 35000` (= 35.000 DT), stock, `occasions: ["aid"]`, plus a photo.
  - If the admin types `35.050`, the model refuses it, because prices go in steps of 0.100 DT.
- Ramadan is over: `PATCH /admin/products/:id` with `{ "isActive": false }` on Zlabia. It disappears from the shop but stays in the database and in old orders.
- Price change: `PATCH` the price. **Old orders keep the old price** thanks to the snapshot in `Order.items`.

**During the day: orders arrive** (phase 7)
1. Amira pays online, so an order is created with status **`pending`**.
2. Stripe (or the mock provider) confirms the payment through the **webhook**. The server, not the admin, moves the order to **`paid`** and decreases the stock.
3. The admin opens `GET /admin/orders?status=paid` and sees what to prepare.
4. The admin moves the order forward with `PATCH /admin/orders/:id/status`:
   ```
   pending ──► paid ──► preparing ──► ready ──► delivered
      │          │
      └──► cancelled ◄┘      (cancel only from pending or paid)
   ```
   The rule already exists in `src/models/Order.js` (`ORDER_TRANSITIONS` + `Order.canTransition()`). If the admin tries `delivered → preparing`, or skips from `paid` straight to `delivered`, the API answers with an error. The status always tells the truth.

**Evening: look at the numbers** (phase 7)
- `GET /admin/stats` returns orders per day and best sellers (for example, baklawa is #1 before a wedding season).
- `GET /admin/users` lists the customers.

### What already exists today for the admin (phase 3)
- The `role` field on `User` and the seeded admin account.
- The order status rules (`ORDER_TRANSITIONS`).
- `isActive` on products, `stock`, `unit`, `occasions`.
- The error shape the admin screens in Angular will display.

The routes that *use* these arrive in phases 4, 5 and 7.

---

## 6. Try it yourself now
1. `docker start mongo`, then in `patisserie-api/`: `npm run seed`, then `npm run dev`.
2. Postman: run **Health check**, then **Unknown route** (404) and **Malformed JSON** (400) to see the error shape.
3. Open **MongoDB Compass**, connect to `mongodb://127.0.0.1:27017`, open the `patisserie` database:
   - in `users`: find the admin (`role: "admin"`) and see that the password is stored only as a hash
   - in `products`: see the prices in millimes
   - in `orders`: see the snapshots and statuses
4. Open `http://localhost:3000/api/docs` to see Swagger.
5. Change `.env` to a wrong `MONGODB_URI` (like `abc`) and run `npm run dev`. The config check stops the app with a clear message. Put it back afterwards.
