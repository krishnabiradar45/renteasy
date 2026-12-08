# renteasy

A responsive rental platform for homes, shops, electronics and furniture. Built with React, Vite, Express, SQLite and session authentication.

## Run locally

Requirements: Node.js 18 or newer and npm.

```bash
npm install
Copy-Item .env.example .env   # PowerShell; on macOS/Linux: cp .env.example .env
npm run dev
```

Open http://localhost:5173. The API runs on http://localhost:4000. SQLite schema and demonstration data are created automatically in `server/rentease.db` on first start. The database file is ignored by Git.

Demo accounts (password: `demo1234`):

| Role | Email |
| --- | --- |
| Owner | maya@rentease.demo |
| Owner | oliver@rentease.demo |
| Customer | ava@rentease.demo |

Create another account through Register to try either account type.

## Production build

```bash
npm run build
npm start
```

Set a long random `SESSION_SECRET` and `NODE_ENV=production` in production. `npm start` serves both the API and built React app from the same origin.

## Deploy on Railway

1. Push this repository to GitHub and create a Railway project from that repository.
2. Add a Railway Volume to the service and mount it at `/data`.
3. Add variables `RAILWAY_VOLUME_MOUNT_PATH=/data`, `SESSION_SECRET` (a long random value), and `NODE_ENV=production`.
4. Deploy. Railway reads `railway.json`, builds the frontend and starts Express. The health check is `/api/health`.

The SQLite database and sessions are stored in `rentease.db` under the volume mount. Keep the volume attached to preserve accounts, listings and bookings between deploys.

## Architecture

- `src/`: React single-page app, responsive views, reusable cards and dashboard components.
- `server/index.js`: Express REST API, auth, rental CRUD, bookings, reviews and notifications.
- `server/schema.sql`: relational SQLite schema with foreign keys and indexes.
- `server/rentease.db`: generated local database (not committed).

## API overview

Public: `GET /api/health`, `GET /api/categories`, `GET /api/listings`, `GET /api/listings/:id`.

Authentication: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/me`.

Owner: `POST /api/listings`, `GET /api/owner/listings`, `PATCH /api/listings/:id`, `DELETE /api/listings/:id`, `GET /api/bookings`.

Customer: `POST /api/bookings`, `GET /api/bookings`, `PATCH /api/bookings/:id` (cancel pending request), `POST /api/reviews` (completed booking only).

Shared: `GET /api/notifications`, `PATCH /api/profile`.

## Notes
- Listing prices are entered and displayed in Indian rupees (INR, ₹).

- Passwords are hashed with bcryptjs. Sessions are stored in SQLite with HTTP-only cookies. Role checks and parameterized SQL protect private operations.
- Approved booking date ranges cannot overlap. Rental estimates use calendar days, rounded-up weeks or 30-day months depending on the listing period.
- The online payment option is deliberately marked **not connected**. It records the preference and `not_connected` status; no payment is processed. Offline requests record `unpaid`.
- Listing covers accept public image URLs. Cloudinary credentials are not included; configure Cloudinary before enabling managed image uploads.
- The Explore page includes an AI rental assistant. Set `OPENAI_API_KEY` in `.env` (and optionally `OPENAI_MODEL`) to enable conversational recommendations grounded in currently active listings. The key stays on the server; the assistant needs internet access and a configured OpenAI API account.
- Location text is stored and displayed. Search includes a “Use my location” option that requests browser geolocation permission and resolves the coordinates to a place name with OpenStreetMap Nominatim; device location requires a secure context (HTTPS or localhost).
- Search, category, location and price filters are supported. Contact owner opens an email link. Contact page form is a demo and does not deliver email.
- Notifications are persisted and created when a booking is requested or its status changes. The current UI does not include a notification center.
- Reviews are supported by the API for completed rentals; review entry UI is not included yet. Profile editing covers name/phone; password change is not included.
