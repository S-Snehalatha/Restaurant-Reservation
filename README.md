cd # Restaurant Reservation Management System

A full-stack MERN application for managing restaurant table reservations, with
separate customer and admin experiences, JWT authentication, and server-side
conflict/capacity validation.

**Live demo:** _add your deployed frontend URL here_
**Backend API:** _add your deployed backend URL here_

---

## Tech stack

- **Frontend:** React 19 (Vite), React Router, Tailwind CSS, Axios
- **Backend:** Node.js, Express
- **Database:** MongoDB (Mongoose)
- **Auth:** JWT (access token, 7-day expiry by default)

---

## Project structure

```
restaurant-reservation-system/
├── backend/
│   ├── config/db.js              # Mongo connection
│   ├── models/                   # User, Table, Reservation schemas
│   ├── middleware/                # auth (protect/authorize), validators, error handler
│   ├── controllers/               # auth, table, reservation business logic
│   ├── routes/                    # Express routers
│   ├── utils/constants.js         # shared TIME_SLOTS + status enums
│   ├── utils/seed.js              # seeds tables + a default admin user
│   └── server.js
└── frontend/
    ├── src/api/                   # axios instance + endpoint wrappers
    ├── src/context/AuthContext.jsx
    ├── src/components/            # Navbar, ProtectedRoute, Alert
    └── src/pages/                 # Home, Login, Register, CustomerDashboard, AdminDashboard
```

---

## Setup instructions

### Phase 1 — Local setup

1. Backend

```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env`, then fill in:

```env
MONGO_URI=<your Atlas connection string>
JWT_SECRET=<any long random string>
ADMIN_INVITE_CODE=<any admin invite code>
```

Then run:

```bash
npm run seed     # creates 8 tables + default admin user
npm run dev      # starts server on http://localhost:5000
```

2. Frontend

```bash
cd frontend
npm install
cp .env.example .env
npm run dev      # starts on http://localhost:5173
```

The frontend `.env` only needs `VITE_API_URL` for the API base URL.

3. Test in the browser

Open `http://localhost:5173` and verify:

- Register as a customer and book a table.
- Try booking the same table/date/slot again; it should return a conflict error.
- Log in as admin (`admin@restaurant.com` / `Admin@123`) and view all reservations.
- Filter by date, edit one reservation, and cancel another.
- Try booking more guests than a table's capacity to confirm validation errors.

### Phase 2 — Deployment

1. Push to GitHub

```bash
cd ..
git add .
git commit -m "Restaurant reservation system"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

2. Deploy backend to Render

- Create a new Render Web Service.
- Root Directory: `backend`
- Build command: `npm install`
- Start command: `npm start`
- Add env vars: `MONGO_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `ADMIN_INVITE_CODE`, `CLIENT_ORIGIN`, `NODE_ENV=production`
- Deploy and copy the service URL.
- Run the seed script once against Atlas: either via Render Shell or locally with `MONGO_URI=<atlas-uri> npm run seed`.

3. Deploy frontend to Vercel

- Import the repo in Vercel.
- Root Directory: `frontend`
- Build command: `npm run build`
- Output Directory: `dist`
- Add env var: `VITE_API_URL=https://<your-render-api>/api`
- Deploy and copy the live URL.

4. Close the loop

- Update `CLIENT_ORIGIN` in Render to your Vercel URL.
- Redeploy the backend so CORS allows the live frontend.
- Test the live URL end-to-end.

### Phase 3 — Submit

- Add the live demo URL and backend API URL to the top of this README.
- Submit the GitHub repo link, live Vercel URL, and README notes.

### Default admin login (after `npm run seed`)

- Email: `admin@restaurant.com`
- Password: `Admin@123`

Change `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` in `backend/.env` before
seeding if you want different credentials. To create additional admin
accounts through the UI, register normally and enter the `ADMIN_INVITE_CODE`
set in `backend/.env`.

---

## Assumptions made

- Single restaurant, single location, no multi-tenant support.
- A fixed set of tables, seeded via `npm run seed` (8 tables, capacities 2–8).
  Admins can add/deactivate/delete tables afterward from the Tables tab.
- Reservations use **fixed hourly time slots** (11:00–21:00) rather than
  freeform times, so slot comparisons for conflict detection are exact
  string matches rather than time-range overlap math. This was a deliberate
  simplification for reliability within the assignment timeframe — real
  restaurants often use freeform times with duration-based overlap checks
  (see "Areas for improvement").
- One reservation = one table for the full slot (no partial-table sharing).
- Cancelled reservations free up their table/slot for rebooking; there's no
  "no-show" or "completed" status, since it wasn't in scope.
- `role` is never accepted directly from the client on registration. It's
  either `customer` by default, or `admin` if a correct `ADMIN_INVITE_CODE`
  is supplied — this avoids letting anyone self-assign admin via a crafted
  request body.

---

## Reservation & availability logic

Conflict prevention is enforced at **two layers**, because relying on
application logic alone is a known race-condition trap (two users hitting
"book" for the same table/slot within milliseconds of each other):

1. **Application-level check** (`reservationController.createReservation`):
   before inserting, the server looks up whether a `confirmed` reservation
   already exists for that `(table, date, timeSlot)`, and checks the
   table's `capacity >= guests`. This gives fast, friendly error messages
   for the common case.

2. **Database-level backstop** (`models/Reservation.js`): a **partial
   unique index** on `{ table, reservationDate, timeSlot }`, scoped to
   `status: 'confirmed'`, is enforced by MongoDB itself. If two requests
   both pass the application-level check at nearly the same instant, only
   one insert can succeed — the second throws a Mongo duplicate-key error
   (code `11000`), which the centralized error handler converts into a
   clean `409 Conflict` response instead of a 500. The index is *partial*
   (only applies to `confirmed` reservations) so a cancelled reservation
   doesn't block the same table/slot from being rebooked.

Customers can optionally pick a specific table from the availability check,
or let the server auto-assign the smallest table that fits their party size
(`GET /api/reservations/availability?date=...&timeSlot=...&guests=...`).

Admin edits to a reservation (`PUT /api/reservations/:id`) re-run the same
capacity + conflict checks whenever the table, date, or time slot changes,
so an admin can't accidentally create a double-booking either.

---

## Role-based access control (User vs Admin)

- Every protected route runs through `middleware/authMiddleware.js`:
  - `protect` verifies the JWT and attaches `req.user`.
  - `authorize('admin')` restricts specific routes to admins.
- **Customer-only:** create/view/cancel *their own* reservations
  (ownership is checked server-side by comparing `reservation.user` to
  `req.user._id` — a customer cannot cancel someone else's booking even by
  guessing an ID).
- **Admin-only:** view all reservations, filter by date, update or cancel
  *any* reservation, manage tables (create/update/deactivate/delete).
- The frontend also gates routes with `<ProtectedRoute role="...">`, and
  the Navbar/UI visually distinguish the admin console (badge + separate
  `/admin` route with a tabbed Reservations/Tables interface) from the
  customer dashboard. This is a UX convenience only — the real enforcement
  is server-side, since client-side checks can always be bypassed.

---

## API overview

| Method | Route                              | Access          | Purpose                          |
|--------|-------------------------------------|-----------------|-----------------------------------|
| POST   | /api/auth/register                  | Public          | Register (customer, or admin w/ invite code) |
| POST   | /api/auth/login                     | Public          | Login, returns JWT               |
| GET    | /api/auth/me                        | Private         | Current user info                |
| GET    | /api/tables                         | Private         | List tables                      |
| POST   | /api/tables                         | Admin           | Create table                     |
| PUT    | /api/tables/:id                     | Admin           | Update table (capacity/active)   |
| DELETE | /api/tables/:id                     | Admin           | Delete table (blocked if active reservations exist) |
| GET    | /api/reservations/availability      | Private         | Free tables for date/slot/guests |
| POST   | /api/reservations                   | Private         | Create reservation               |
| GET    | /api/reservations/my                | Private         | Own reservations                 |
| PATCH  | /api/reservations/:id/cancel        | Private (owner) | Cancel own reservation           |
| GET    | /api/reservations?date=YYYY-MM-DD   | Admin           | All reservations, optional date filter |
| PUT    | /api/reservations/:id               | Admin           | Update any reservation           |
| PATCH  | /api/reservations/:id/cancel-admin  | Admin           | Cancel any reservation           |

---

## Deployment (Vercel + Render + MongoDB Atlas)

### 1. MongoDB Atlas
1. Create a free cluster at [mongodb.com/atlas](https://www.mongodb.com/atlas).
2. Create a database user and password.
3. Under Network Access, allow access from anywhere (`0.0.0.0/0`) for
   simplicity, or Render's specific IPs for tighter security.
4. Copy the connection string into `MONGO_URI`.

### 2. Backend on Render
1. Push this repo to GitHub.
2. On [render.com](https://render.com), create a **New Web Service**, point
   it at the repo, set **Root Directory** to `backend`.
3. Build command: `npm install`. Start command: `npm start`.
4. Add environment variables: `MONGO_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`,
   `ADMIN_INVITE_CODE`, `CLIENT_ORIGIN` (set this to your Vercel URL once you
   have it, e.g. `https://your-app.vercel.app`), `NODE_ENV=production`.
5. Deploy. Once live, note the URL (e.g. `https://your-api.onrender.com`).
6. Run the seed script once, either locally against the Atlas URI
   (`MONGO_URI=<atlas-uri> npm run seed`) or via Render's shell.

### 3. Frontend on Vercel
1. On [vercel.com](https://vercel.com), import the same repo, set **Root
   Directory** to `frontend`.
2. Framework preset: Vite. Build command: `npm run build`. Output dir: `dist`.
3. Add environment variable `VITE_API_URL=https://your-api.onrender.com/api`.
4. Deploy. `vercel.json` in this folder handles SPA routing so refreshing
   `/dashboard` etc. doesn't 404.
5. Go back to Render and update `CLIENT_ORIGIN` to your final Vercel URL,
   then redeploy the backend so CORS allows it.

Render's free tier spins down on inactivity, so the first request after a
period of idle time can take ~30–60 seconds to wake up.

---

## Known limitations

- Fixed hourly slots rather than freeform reservation times/durations.
- No email/SMS notifications or reminders (explicitly out of scope).
- No pagination on admin's "all reservations" view — fine for assignment
  scale, would need it for a real multi-table, high-volume restaurant.
- No automated test suite (unit/integration tests) due to the 48-hour scope.
- Table management UI allows delete only when a table has zero *active*
  reservations, but doesn't yet show *which* reservations are blocking a
  delete — admin has to check the Reservations tab separately.
- Single JWT access token with no refresh-token rotation; token expiry
  simply logs the user out.

## Areas for improvement with additional time

- Freeform time input with real interval-overlap conflict detection
  (instead of fixed slots) and configurable table turn-around time.
- Automated tests (Jest/Supertest for API, React Testing Library for UI),
  especially concurrency tests for the double-booking backstop.
- Waitlist support when a slot is fully booked.
- Admin analytics (occupancy by day/time, no-show tracking).
- Rate limiting and stronger password policy on auth routes.
- Refresh tokens + shorter-lived access tokens.
