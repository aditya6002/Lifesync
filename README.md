# LifeSync

A full-stack personal productivity, journaling, expense tracking, and unified activity calendar platform built with **React 19**, **Vite 8**, **Tailwind CSS v4**, **Redux Toolkit**, **Express 5**, and **MongoDB (Mongoose 9)**.

> For an exhaustive file-by-file breakdown of every folder in this repository, see [`DOCUMENTATION.md`](./DOCUMENTATION.md).

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture Overview](#architecture-overview)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Frontend Routes](#frontend-routes)
- [API Reference](#api-reference)
  - [Health Check](#health-check)
  - [Authentication & Profile](#authentication--profile)
  - [App Lock](#app-lock)
  - [Journal](#journal)
  - [Notes](#notes)
  - [Tasks](#tasks)
  - [Expenses](#expenses)
  - [Unified Activity Calendar](#unified-activity-calendar)
- [Security & Encryption](#security--encryption)
- [Testing](#testing)
- [Known Issues & Integration Notes](#known-issues--integration-notes)

---

## Features

- **Authentication & Account Management**: Registration, username reservation (1-hour TTL), login via email or username, JWT access/refresh token cookies (`1h` / `7d`), logout with MongoDB token blacklisting, email OTP verification, password change/reset via Nodemailer, soft-delete/account deactivation with TTL cleanup, and account reactivation.
- **Backend-Synced App Lock**: 4-digit PIN passcode hashed with `bcrypt` and stored on the user document in MongoDB. Supports configurable auto-lock (`immediately`, `1m`, `5m`, `tabSwitch`, `never`), lock toggle, PIN removal, and forgot-PIN recovery verified via account password.
- **Encrypted Personal Journal**: Apple Journal-inspired UI with dedicated stylesheet (`journal.css`), writing/reading views, mood tags, writing prompts, live word counts, streak overview, search/filtering, pagination, and per-user **AES-256-GCM** encryption at rest using **HKDF-SHA256** key derivation.
- **Expense & Income Tracking**: Full CRUD for income and expense records, 40 predefined categories, filtering by type/category/search/date range, financial summary (total income, total expenses, net savings, category breakdown, 12-month trends, recent transactions), and add/edit modal with quick amount presets.
- **Unified Activity Calendar**: Monthly grid aggregating journals, tasks, expenses, and notes by date from `/api/v1/activity/month`, pulse summary strip, color-coded day indicators, and a daily activity inspector with type filters and direct task toggling.
- **Dashboard**: Interactive overview combining a mini calendar with navigation shortcuts, KPI stat cards, activity line/area chart, task checklist panel (with backend sync and `localStorage` fallback), quick notes widget, and latest journal entry preview card.
- **Light & Dark Mode**: Persistent theme switching via `ThemeContext` (`data-theme="dark"` and `.dark` class) synced with Tailwind CSS v4 `@custom-variant dark` and custom Journal dark mode overrides.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4 (`@tailwindcss/vite`), React Router DOM v7, Redux Toolkit, React Redux, Axios, Lucide React |
| **Backend** | Node.js (ES Modules), Express 5, MongoDB, Mongoose 9 |
| **Security** | `bcrypt`, `jsonwebtoken`, `helmet`, `cookie-parser`, `express-rate-limit`, `express-validator`, Node `crypto` (AES-256-GCM + HKDF-SHA256) |
| **Email** | Nodemailer |
| **Testing & Tooling** | Jest 30, Supertest, Nodemon, `cross-env`, ESLint 10 |

---

## Architecture Overview

```mermaid
flowchart LR
    U[Browser / React 19 SPA] -->|Vite Dev Proxy /api| API[Express 5 API :8080]
    U -.->|Fallback cache| LS[(localStorage / sessionStorage)]

    subgraph Frontend
        U --> R[React Router v7]
        R --> P[Protected Outlet]
        P --> L[AppLayout: Nav, Sidebar, Lock Modals]
        L --> PG[Dashboard, Journal, Expenses, Calendar]
        U --> ST[Redux Toolkit: auth & journal slices]
        U --> CTX[ThemeContext & LockContext]
    end

    subgraph Backend
        API --> MW[CORS, Helmet, Morgan, CookieParser, Rate Limiters]
        MW --> RT[Routes: auth, journal, note, task, expense, activity]
        RT --> CT[Controllers + AES-256-GCM Helper]
        CT --> DB[(MongoDB via Mongoose 9)]
        CT --> EM[Nodemailer SMTP]
    end
```

---

## Project Structure

```text
LifeSync/
├── README.md                          # Project overview, setup, API reference
├── DOCUMENTATION.md                   # Complete folder-by-folder & file-by-file documentation
├── backend/
│   ├── server.js                      # DB connection & HTTP server bootstrap (:8080)
│   ├── package.json                   # Backend dependencies & scripts
│   ├── jest.config.js                 # Jest configuration (node env, setup file)
│   ├── jest.setup.js                  # Loads .env before Jest runs
│   ├── nodemon.json                   # Dev watcher config (watches src/, PORT=8080)
│   ├── lifesyncBackend.json           # Design/schema blueprint notes
│   ├── .env.example                   # Environment template (currently empty)
│   └── src/
│       ├── app.js                     # Express app, middleware stack, routes, error handlers
│       ├── __test__/                  # Jest + Supertest suites (health, auth)
│       ├── config/                    # MongoDB connection helper (db.js)
│       ├── controllers/               # Request handlers for all 6 domains
│       ├── helper/                    # OTP generator & AES-256-GCM encryption helper
│       ├── middleware/                # AppError, auth guard, validator, rate limiters
│       │   ├── auth/                  # Auth-specific rate limiters
│       │   └── features/              # Feature & journal rate limiters
│       ├── models/
│       │   ├── auth/                  # User, BlackList, ReserveUsername schemas
│       │   └── features/              # Journal, Note, Task, Expense schemas
│       ├── routes/                    # Express routers for auth, journal, note, task, expense, activity
│       ├── services/                  # Nodemailer email service (verification, OTP, password reset)
│       └── utils/                     # wrapAsync, ObjectId validators, form validators
│           ├── auth/                  # 10 auth/profile/password express-validator files
│           ├── journal/               # Journal creation/edit validator
│           └── task/                  # Task form validator
└── frontend/
    ├── index.html                     # SPA HTML shell
    ├── package.json                   # Frontend dependencies & scripts
    ├── vite.config.js                 # Vite + React + Tailwind v4 + /api proxy config
    ├── eslint.config.js               # ESLint flat config for JS/JSX + React Hooks
    ├── README.md                      # Default Vite template notes
    ├── package_info.txt               # Snapshot copy of package.json
    └── src/
        ├── main.jsx                   # React root mount + index.css import
        ├── App.jsx                    # Redux Provider, ThemeProvider, LockProvider, RouterProvider
        ├── index.css                  # Tailwind v4 setup, theme tokens, scrollbar, bottom-nav styles
        ├── journal.css                # Dedicated Apple Journal UI & dark mode stylesheet
        ├── api/                       # Axios client & domain API wrappers
        ├── app/                       # React Router route tree (app.routes.jsx)
        ├── assets/                    # Static assets (logo.jpeg)
        ├── common/                    # Shared chrome: Nav (topbar) & Sidebar (bottom dock)
        ├── components/
        │   ├── AppLayout.jsx          # Authenticated shell with ambient background & lock modals
        │   ├── Protected.jsx          # Session gate verifying /auth/me before rendering Outlet
        │   ├── calendar/              # 6 modular Calendar page components
        │   ├── dashboard/             # 8 modular Dashboard page components
        │   ├── expenses/              # 7 modular Expenses page components
        │   └── lock/                  # 4 modular App Lock screen & modal components
        ├── context/                   # ThemeContext & LockContext
        ├── pages/                     # Route-level pages (Dashboard, Calendar, Expenses, Journal)
        │   └── auth/                  # Login & Register pages
        └── store/                     # Redux Toolkit store & slices (authSlice, journalSlice)
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended)
- **npm**
- **MongoDB** instance (local or MongoDB Atlas)
- **SMTP credentials** (optional; required for email OTP verification and password reset emails)

### Backend Setup

```bash
cd backend
npm install
# Create and populate backend/.env using the variables listed below
npm run dev
```

The backend connects to MongoDB via `MONGO_URI` and starts listening on **`http://localhost:8080`**.

### Frontend Setup

```bash
cd frontend
npm install
# Optional: create frontend/.env with VITE_API_URL (defaults to /api/v1 via Vite proxy)
npm run dev
```

Vite proxies `/api` requests to `http://localhost:8080`, so cookies work seamlessly on the same origin during local development.

---

## Environment Variables

### Backend (`backend/.env`)

> `backend/.env.example` is currently empty. Define the following keys in `backend/.env` based on references in the codebase:

| Variable | Description |
| --- | --- |
| `MONGO_URI` | MongoDB connection string used by `src/config/db.js` |
| `NODE_ENV` | Runtime mode (`development` enables error stack traces in responses) |
| `JWT_SECRET` | Secret key for signing/verifying `1h` access tokens |
| `JWT_REFRESH_SECRET` | Secret key for signing/verifying `7d` refresh tokens |
| `CRYPTO_SECRET_KEY` | **Required for Journal encryption**: exactly **64 hex characters** (32 bytes) used as HKDF master key for AES-256-GCM |
| `CRYPTO_ALGORITHM` | Present in `.env` (current `hashing.helper.js` hardcodes `aes-256-gcm`) |
| `SALT` | Present in `.env` (bcrypt salt rounds are currently hardcoded to `10` in code) |
| `EMAIL_HOST` | SMTP host for Nodemailer |
| `EMAIL_PORT` | SMTP port |
| `EMAIL_SECURE` | `"true"` for TLS/SSL, `"false"` otherwise |
| `EMAIL_USER` | SMTP authentication username |
| `EMAIL_PASS` | SMTP authentication password |
| `EMAIL_FROM` | Sender email address displayed in outbound emails |
| `BACKEND_URL` | Base backend URL used in email verification & password reset links |

### Frontend (`frontend/.env`)

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_URL` | `/api/v1` | Base URL for Axios requests in `src/api/apiClient.js` |

---

## Available Scripts

### Backend (`/backend`)

| Script | Command | Description |
| --- | --- | --- |
| `npm run dev` | `nodemon server.js` | Start server with hot reload watching `src/` |
| `npm start` | `node server.js` | Start server in standard Node mode |
| `npm test` | `cross-env NODE_OPTIONS=--experimental-vm-modules jest --runInBand --detectOpenHandles --silent` | Run all Jest test suites |
| `npm run test:health` | `... jest src/_test/health.test.js ...` | Health test script *(see Known Issues below regarding folder name)* |
| `npm run test:auth` | `... jest src/_test/auth.test.js ...` | Auth test script *(see Known Issues below regarding folder name)* |
| `npm run test:watch` | `jest --watch` | Run Jest in watch mode |

### Frontend (`/frontend`)

| Script | Command | Description |
| --- | --- | --- |
| `npm run dev` | `vite` | Start Vite dev server with HMR and `/api` proxy |
| `npm run build` | `vite build` | Build production bundle into `dist/` |
| `npm run lint` | `eslint .` | Lint JS/JSX files with ESLint flat config |
| `npm run preview` | `vite preview` | Preview the production build locally |

---

## Frontend Routes

Defined in [`frontend/src/app/app.routes.jsx`](frontend/src/app/app.routes.jsx):

| Path | Access | Component | Notes |
| --- | --- | --- | --- |
| `/login` | Public | `Login` | Redirects to `/` when authenticated |
| `/signup` | Public | `Register` | Creates account & redirects to `/` |
| `/` | Protected | `DashboardPage` | Mini calendar, KPIs, chart, tasks, notes, last journal |
| `/journal` | Protected | `JournalPage` | Apple Journal UI (uses `journal.css`) |
| `/expenses` | Protected | `ExpensesPage` | Expense & income tracker with metrics and modal |
| `/calendar` | Protected | `CalendarPage` | Unified monthly activity calendar |
| `/tasks` | Protected | Placeholder `<h1>Tasks</h1>` | Linked from bottom nav |
| `/notes` | Protected | Placeholder `<h1>Notes</h1>` | Linked from bottom nav |
| `/profile` | Protected | Placeholder `<h1>Profile</h1>` | Linked from bottom nav |
| `*` | Public | 404 heading | Fallback for unknown paths |

---

## API Reference

All API routes are mounted under `/api/v1` in `backend/src/app.js`. Auth routes are also aliased at `/auth`.

### Health Check

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/v1/health` | Public | Returns server status, timestamp, uptime, and environment |

### Authentication & Profile

Base path: `/api/v1/auth` (also `/auth`)

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/register` | Public | Register a new user, hash password, issue JWT cookies, send OTP |
| `POST` | `/login` | Public | Authenticate with `loginId` (email or username) and `password` |
| `POST` | `/logout` | Private | Blacklist current tokens and clear auth cookies |
| `POST` | `/username` | Public | Check availability and reserve username for 1 hour |
| `POST` | `/send-email` | Private | Send email verification OTP |
| `POST` | `/verify-email` | Private | Verify 6-digit email OTP |
| `GET` | `/me` | Private | Return current user; refreshes expired access token if refresh token is valid |
| `GET` | `/profile` | Private | Retrieve full user profile details |
| `POST` | `/profile` | Private | Edit user profile fields |
| `POST` | `/change-password` | Private | Change password for signed-in user |
| `POST` | `/reset-password` | Public | Send password reset email link (15m JWT) |
| `POST` | `/set-password` | Public | Set new password using `?token=` query param |
| `DELETE` | `/delete-account` | Private | Deactivate/schedule deletion after password confirmation |
| `POST` | `/activate-account` | Public | Reactivate a deactivated account |

### App Lock

Base path: `/api/v1/auth/app-lock` (all endpoints require authentication)

| Method | Endpoint | Body | Description |
| --- | --- | --- | --- |
| `GET` | `/status` | — | Return `{ isLockEnabled, hasPasscode, autoLock }` |
| `POST` | `/set` | `{ passcode, autoLock }` | Set or replace 4-digit PIN (bcrypt hashed) and enable lock |
| `POST` | `/verify` | `{ passcode }` | Verify 4-digit PIN |
| `POST` | `/toggle` | `{ isLockEnabled }` | Enable or disable lock screen |
| `POST` | `/settings` | `{ autoLock }` | Update auto-lock mode (`immediately`, `1m`, `5m`, `tabSwitch`, `never`) |
| `DELETE` | `/` | `{ currentPasscode }` | Remove passcode and disable lock |
| `POST` | `/forgot` | `{ accountPassword, newPasscode? }` | Verify account password to reset or remove passcode |

### Journal

Base path: `/api/v1/journal` (all endpoints require authentication)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Paginated list of decrypted journal entries (`?skip=0&limit=15`) |
| `POST` | `/` | Create encrypted journal entry (`{ title, content }`) |
| `GET` | `/last` | Latest decrypted journal entry with `wordCount`, `date`, `tag`, `mood` |
| `GET` | `/:journalId` | Single decrypted journal entry |
| `PATCH` | `/:journalId` | Update and re-encrypt journal entry |
| `DELETE` | `/:journalId` | Permanently delete journal entry |

### Notes

Base path: `/api/v1/note` (all endpoints require authentication)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Paginated list of notes (`?skip=0&limit=15`) |
| `POST` | `/` | Create note (`{ title, content }`) |
| `GET` | `/:noteId` | Retrieve single note |
| `PATCH` | `/:noteId` | Update note |
| `DELETE` | `/:noteId` | Delete note |

### Tasks

Base path: `/api/v1/task` (all endpoints require authentication)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Paginated list of tasks sorted by `dueDate` & `startingTime` |
| `POST` | `/` | Create task (`title`, `note?`, `dueDate`, `startingTime`, `endingTime`, `priority?`) |
| `GET` | `/:taskId` | Retrieve single task |
| `PUT` | `/:taskId` | Update full task details |
| `PATCH` | `/:taskId` | Toggle task completion status |
| `DELETE` | `/:taskId` | Delete task |

### Expenses

Base path: `/api/v1/expense` (all endpoints require authentication)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Filterable list (`type`, `category`, `search`, `startDate`, `endDate`, `skip`, `limit`) |
| `POST` | `/` | Create expense or income record |
| `GET` | `/summary` | Yearly stats (`?year=`): totals, net savings, category breakdown, 12-month trends, recent 6 transactions |
| `GET` | `/:expenseId` | Retrieve single expense/income record |
| `PUT` | `/:expenseId` | Update expense/income record |
| `DELETE` | `/:expenseId` | Delete expense/income record |

### Unified Activity Calendar

Base path: `/api/v1/activity` (requires authentication)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/month` | Aggregated `activities` grouped by `YYYY-MM-DD` and monthly `counts` (`?year=&month=`) |

---

## Security & Encryption

- **Journal Encryption (`backend/src/helper/hashing.helper.js`)**: Uses **AES-256-GCM** with a random 12-byte IV per record and a 16-byte auth tag. Keys are derived per user via **HKDF-SHA256** (`masterSecret` + `userId` salt + `"LifeSync-journal-encryption-v1"` info). Ciphertext format: `v1:<ivHex>:<encryptedHex>:<authTagHex>`.
- **Authentication**: Passwords and 4-digit app lock passcodes are hashed with `bcrypt` (cost 10). Access (`1h`) and refresh (`7d`) JWTs are stored in cookies; logged-out tokens are persisted in the `BlackList` TTL collection.
- **HTTP Hardening**: `helmet`, dynamic CORS with credentials, `express.json`/`urlencoded` `5mb` body limits, `trust proxy`, and layered rate limiters (`globalLimiter`, auth limiters, feature limiter, journal limiter).
- **Automatic Cleanup (MongoDB TTL Indexes)**: `BlackList` (`expiresAt`), `ReserveUsername` (`expireAt`, 1h), and `deleteIn` soft-delete TTL fields on `User`, `Journal`, `Note`, `Task`, and `Expense`.

---

## Testing

Backend tests live in `backend/src/__test__/`:
- `health.test.js` — Tests server health endpoint.
- `auth.test.js` — Mocks `User`, `emailService`, `bcrypt`, and `getOTP` to test `POST /api/v1/auth/register`.

Run all tests from `backend/`:
```bash
npm test
```

---

## Known Issues & Integration Notes

The following discrepancies exist in the current codebase and are worth noting when developing or debugging:

1. **Frontend vs Backend Route Naming Mismatches**:
   - `frontend/src/api/note.api.js` calls `/notes`, while the backend mounts `note.routes.js` at `/api/v1/note`.
   - `frontend/src/api/task.api.js` calls `/tasks` and `/tasks/clear-completed`, while the backend mounts `task.routes.js` at `/api/v1/task` without a `clear-completed` route.
2. **Encryption Helper Signature Mismatch**:
   - `encrypt(text, userId)` and `decrypt(encryptedText, userId)` in `backend/src/helper/hashing.helper.js` require `userId`, which `journal.controller.js` supplies properly. However, `note.controller.js`, `task.controller.js`, and `safeDecrypt()` in `activity.controller.js` call `encrypt`/`decrypt` without passing `userId`.
3. **Minor Controller Bugs**:
   - `backend/src/controllers/note.controller.js` line 55 uses lowercase `note.findOne(...)` instead of `Note.findOne(...)` (shadowing the `Note` model).
   - `backend/src/controllers/task.controller.js` (`deleteTask`, `getTask`, `toggleTask`) sends a `400` response when `!task` without `return`, which falls through.
   - `backend/src/controllers/activity.controller.js` selects `isDone` on `Task`, while `task.model.js` defines the completion boolean field as `status`.
   - `backend/src/controllers/journal.controller.js` (`addJournal` / `editJournal`) currently hardcodes `tags: "#trytofigureout"` and `addJournal` hardcodes `mood: "calm"`.
4. **Rate Limiter Ordering**:
   - `globalLimiter` (`30` requests per minute per IP) runs before all routes, including health checks and feature routes (which also apply `featureRateLimiter`: 50 requests / 2 min).
   - `usernameLimiter` in `authRateLimit.middleware.js` sets `windowMs: 10 * 10 * 1000` (100 seconds) despite its `// 10 mins` comment.
5. **Test Suite Paths**:
   - `backend/package.json` scripts `test:health` and `test:auth` point to `src/_test/...`, while the actual folder is `src/__test__/`.
   - `backend/src/__test__/health.test.js` requests `/api/health`, while `app.js` exposes `/api/v1/health`.
6. **Frontend Favicon & Template Files**:
   - `frontend/index.html` references `./src/assets/logo.png`, while `frontend/src/assets/` contains `logo.jpeg`.
   - `backend/.env.example` is currently empty.
   - `frontend/src/pages/DashboardPage.jsx` displays `LeftSidePage1`/`RightSidePage1` with static demo metrics and chart data alongside `LeftSidePage2`/`QuickNotes`/`LastJournalCard` which attempt backend sync with `localStorage` fallbacks.
7. **Placeholder Routes**:
   - `/tasks`, `/notes`, and `/profile` in `frontend/src/app/app.routes.jsx` currently render placeholder `<h1>` elements.
8. **Journal Sidebar & Bottom Dock**:
   - `frontend/src/journal.css` is intentionally preserved alongside Tailwind CSS v4 so the Apple Journal UI stays unchanged.
   - Bottom navigation dock styles (`.bottom-nav`, `.nav-item`, `.nav-divider`) live in `frontend/src/index.css`.
