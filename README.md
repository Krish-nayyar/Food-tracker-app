# WasteLess - AI-Powered Smart Pantry & Food Waste Reduction Platform

A MERN web application that turns a passive grocery list into an active kitchen assistant:
**Track** what you buy, **Watch** expiry dates, and **Cook** AI-suggested recipes that use the
most at-risk ingredients first.

## Quick start (3 commands)

Requirements: **Node.js 18+** (tested on Node 22). Nothing else - no database or API key needed.

```bash
npm run setup     # installs root, server and client dependencies
npm run seed      # creates a demo account with realistic pantry data
npm run dev       # API on :5000, React app on :5173
```

Open **http://localhost:5173** and log in with `demo@wasteless.app` / `demo1234`
(or register your own account).

**Single-server mode** (what you would deploy): `npm start` builds the React app and serves
everything from http://localhost:5000.

**Run the tests:** `npm test` (22 tests: unit, property-based, API integration).

## Works out of the box, upgrades when you add keys

| Feature | Zero-config default | Upgrade (copy `server/.env.example` to `server/.env`) |
|---|---|---|
| Database | Built-in JSON file store (`server/data/db.json`) | `MONGODB_URI=...` uses MongoDB via Mongoose (`docker compose up -d` starts one) |
| AI parsing and recipes | Offline rule-based engine + 16-recipe library | `GROQ_API_KEY=...` uses Groq Llama 3.1 in JSON mode |
| Expiry email alerts | In-app real-time alerts only | `SMTP_*` settings enable Nodemailer emails |
| Donations | Simulated (recorded, no payment) | `STRIPE_SECRET_KEY=...` creates real Stripe Checkout sessions |

If Groq is configured but fails (network, bad JSON), the app silently falls back to the offline engine.

## Features (mapped to the project proposal)

| Objective in the proposal | Where it lives |
|---|---|
| Record and manage food inventory behind secure authentication | JWT + bcrypt auth (`routes/auth.js`), pantry CRUD (`routes/pantry.js`) |
| Prioritise items closest to expiry | `services/expiry.js` - soonest-first sort, urgency levels (expired / use now / use soon / fresh) |
| AI parses natural-language grocery input | Smart Add tab -> `services/ai.js: parseGrocery` -> editable review table |
| AI generates recipes as structured JSON | Recipes tab -> `services/ai.js: generateRecipes` (match %, available and missing ingredients) |
| Alert users before items expire (background scheduler) | `services/scheduler.js` - hourly `node-cron` scan, one alert per item, pushed live over Socket.IO, optional email |
| Show food saved, money saved, carbon avoided | Impact tab -> `services/impact.js` |
| Shopping list from missing ingredients | Recipes -> "Add missing to shopping list" -> Shopping tab |
| Donation option | Impact tab -> `routes/misc.js` (Stripe or simulated) |

## AI processing pipeline

1. Gather the user's active pantry items.
2. Order them so the soonest to expire come first (expired items are excluded from cooking).
3. Build a structured prompt and call Groq Llama 3.1 with `response_format: json_object`.
4. Receive recipes as strict JSON.
5. **Validate server-side**: schema checks, allergy and diet filters, and availability / match % recomputed from the real pantry (the model's claims are not trusted).

This addresses the "reliable AI output" challenge from the proposal: allergen words are blocked
even if the model ignores the instruction (see `tests/ai.test.js`).

## Architecture

```
React SPA (Vite, Zustand, Socket.IO client)
        |  REST /api + WebSocket
Express API (JWT auth, validation, routes)
        |-- Store: JSON file  or  MongoDB (same interface, swappable)
        |-- AI service -> Groq (optional) / offline engine
        |-- node-cron scheduler -> Socket.IO push + Nodemailer (optional)
        '-- Stripe Checkout (optional)
```

```
wasteless/
  server/src/
    app.js, index.js, config.js, seed.js
    db/            fileStore.js, mongoStore.js
    middleware/    auth.js
    routes/        auth, pantry, ai, shopping, misc (notifications, analytics, donations)
    services/      expiry, lexicon, ai, impact, scheduler, mailer
  server/tests/    expiry (incl. fast-check property test), ai, api
  client/src/      App.jsx, api.js, store.js, components/*
```

## REST API (all except auth need `Authorization: Bearer <token>`)

| Method and path | Purpose |
|---|---|
| `POST /api/auth/register`, `/login`; `GET /api/auth/me` | Accounts |
| `GET /api/pantry` (`?status=all`) | Items sorted by expiry priority |
| `POST /api/pantry`, `/api/pantry/bulk` | Add one / many items |
| `PUT /api/pantry/:id`, `DELETE /api/pantry/:id` | Edit / delete |
| `POST /api/pantry/:id/use` `/waste` `/donate` | Resolve an item (feeds the impact dashboard) |
| `POST /api/ai/parse` | `{text}` -> structured items |
| `POST /api/ai/recipes` | `{allergies, diet}` -> ranked recipes |
| `GET/POST/PATCH/DELETE /api/shopping` | Shopping list |
| `GET /api/notifications`, `POST /api/notifications/read-all` | Expiry alerts |
| `GET /api/analytics` | Impact numbers |
| `POST /api/donations` | `{amount}` |
| `GET /api/health` | Shows active database and AI engine |

## Deviations from the slide deck (be ready to explain these)

- **Styling/state:** plain CSS + Zustand instead of Tailwind, React Query and Framer Motion, to keep the project small and easy to run. They can be added later without changing the API.
- **Deployment:** Docker Compose is provided for MongoDB only; Vercel/Render deployment is not included (`npm start` serves the whole app from one process).
- **Stripe:** real Checkout is wired up but only active with a key; otherwise donations are simulated.
- **Tests:** Vitest + Supertest + Fast-Check are all used.
- **Barcode/receipt entry, NGO redistribution, Redis queues, PWA, household sharing** remain *future scope*, as in the proposal.
- **Impact numbers are estimates:** 2.5 kg CO2e per kg of food is a rough average and "pcs" weights are guessed; the UI says so.

## Demo script for your presentation

1. Log in as the demo user: Pantry shows Bread (expired), Milk / Spinach / Paneer (use now).
2. Open the bell: alerts created by the scheduler.
3. Smart Add: paste `2 litres milk, 6 eggs, paneer 200g rs 80, 1 kg tomatoes` -> review -> save.
4. Recipes: allergy `dairy` + Suggest -> no dairy recipes appear. Remove it -> Palak Paneer ranks first.
5. Add missing ingredients to the shopping list.
6. Mark items Used / Wasted, then show the Impact tab and donate.
