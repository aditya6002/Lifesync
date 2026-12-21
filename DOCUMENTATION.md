# LifeSync — Complete Folder & File Documentation

This document provides a thorough, folder-by-folder and file-by-file reference for the entire **LifeSync** repository (`backend/` and `frontend/`).

---

## Table of Contents

1. [Root Directory (`/`)](#1-root-directory-)
2. [Backend (`/backend`)](#2-backend-backend)
   - [Root Configuration & Entry](#21-backend-root-configuration--entry)
   - [`backend/src/__test__/`](#22-backendsrc__test__)
   - [`backend/src/config/`](#23-backendsrcconfig)
   - [`backend/src/controllers/`](#24-backendsrccontrollers)
   - [`backend/src/helper/`](#25-backendsrchelper)
   - [`backend/src/middleware/`](#26-backendsrcmiddleware)
   - [`backend/src/models/`](#27-backendsrcmodels)
   - [`backend/src/routes/`](#28-backendsrcroutes)
   - [`backend/src/services/`](#29-backendsrcservices)
   - [`backend/src/utils/`](#210-backendsrcutils)
3. [Frontend (`/frontend`)](#3-frontend-frontend)
   - [Root Configuration & Entry](#31-frontend-root-configuration--entry)
   - [`frontend/src/` Root Files](#32-frontendsrc-root-files)
   - [`frontend/src/api/`](#33-frontendsrcapi)
   - [`frontend/src/app/`](#34-frontendsrcapp)
   - [`frontend/src/assets/`](#35-frontendsrcassets)
   - [`frontend/src/common/`](#36-frontendsrccommon)
   - [`frontend/src/components/` (Shell & Guards)](#37-frontendsrccomponents-shell--guards)
   - [`frontend/src/components/calendar/`](#38-frontendsrccomponentscalendar)
   - [`frontend/src/components/dashboard/`](#39-frontendsrccomponentsdashboard)
   - [`frontend/src/components/expenses/`](#310-frontendsrccomponentsexpenses)
   - [`frontend/src/components/lock/`](#311-frontendsrccomponentslock)
   - [`frontend/src/context/`](#312-frontendsrccontext)
   - [`frontend/src/pages/`](#313-frontendsrcpages)
   - [`frontend/src/pages/auth/`](#314-frontendsrcpagesauth)
   - [`frontend/src/store/`](#315-frontendsrcstore)
4. [Client Storage Keys Reference](#4-client-storage-keys-reference)
5. [Mongoose Collections & TTL Indexes](#5-mongoose-collections--ttl-indexes)

---

## 1. Root Directory (`/`)

| File / Folder | Purpose |
| --- | --- |
| `README.md` | High-level project overview, setup instructions, environment variables, API reference, security architecture, and known integration notes. |
| `DOCUMENTATION.md` | This exhaustive folder-by-folder and file-by-file documentation. |
| `backend/` | Node.js / Express 5 / MongoDB REST API server. |
| `frontend/` | React 19 / Vite 8 / Tailwind CSS v4 single-page web application. |

---

## 2. Backend (`/backend`)

### 2.1 Backend Root Configuration & Entry

| File | Description |
| --- | --- |
| `backend/server.js` | Application bootstrap: imports `app` from `./src/app.js` and `connectDb` from `./src/config/db.js`. Connects to MongoDB, then starts listening on port `8080`. Exits with code `1` if DB connection fails. |
| `backend/src/app.js` | Configures the Express 5 application: loads `.env`, sets dynamic credentialed CORS headers, JSON/URL-encoded body parsers (`5mb` limit), `trust proxy`, `morgan("dev")`, `helmet()`, `cookieParser()`, `globalLimiter`, health check (`GET /api/v1/health`), mounts all 6 feature routers (`/api/v1/auth` + `/auth` alias, `/api/v1/journal`, `/api/v1/note`, `/api/v1/task`, `/api/v1/expense`, `/api/v1/activity`), 404 handler, and global JSON error handler (exposing `stack` only when `NODE_ENV === "development"`). |
| `backend/package.json` | ES Module (`"type": "module"`) manifest defining runtime dependencies (`express` 5, `mongoose` 9, `bcrypt`, `jsonwebtoken`, `helmet`, `nodemailer`, `express-rate-limit`, `express-validator`, `cookie-parser`, `morgan`, `dotenv`, `crypto`), dev dependencies (`jest` 30, `supertest`, `nodemon`, `cross-env`), and npm scripts. |
| `backend/package-lock.json` | Locked npm dependency tree for reproducible backend installs. |
| `backend/jest.config.js` | Jest config setting `testEnvironment: "node"` and loading `jest.setup.js` via `setupFilesAfterEnv`. |
| `backend/jest.setup.js` | Loads `backend/.env` before executing Jest test suites. |
| `backend/nodemon.json` | Nodemon dev configuration watching `src/` for `.js`/`.json` changes, ignoring `*.test.js` / `*.spec.js`, running `node ./server.js` with `NODE_ENV=development` and `PORT=8080`. |
| `backend/lifesyncBackend.json` | Early backend planning/blueprint JSON listing app features and schema field notes. Not imported at runtime. |
| `backend/.env` | Local environment secrets (not documented by value for security). Contains `MONGO_URI`, `NODE_ENV`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `CRYPTO_SECRET_KEY`, `CRYPTO_ALGORITHM`, `SALT`, `EMAIL_*`, and `BACKEND_URL`. |
| `backend/.env.example` | Placeholder env template file (currently empty). |

---

### 2.2 `backend/src/__test__/`

Automated integration/unit tests using **Jest** (ESM via `--experimental-vm-modules`) and **Supertest**.

| File | Description |
| --- | --- |
| `health.test.js` | Sends `GET /api/health` and asserts HTTP `200` with `{ success: true, message: "server is running", environment, timestamp, uptime }`. *(Note: `app.js` currently mounts `/api/v1/health`, and `package.json` scripts reference `src/_test/` instead of `src/__test__/`.)* |
| `auth.test.js` | Uses `jest.unstable_mockModule` to mock `User`, `email.services.js`, `bcrypt`, and `getOTP.js`. Tests `POST /api/v1/auth/register` for both successful `201` registration (including `Set-Cookie` headers for `accessToken` and `refreshToken`) and `400` duplicate username handling. |

---

### 2.3 `backend/src/config/`

Infrastructure and external service configuration.

| File | Description |
| --- | --- |
| `db.js` | Reads `process.env.MONGO_URI` and exports async `connectDb()` which invokes `mongoose.connect(MONGO_URL)`. |

---

### 2.4 `backend/src/controllers/`

Express route handlers containing business logic, encryption/decryption calls, and database queries.

| File | Exported Handlers | Description |
| --- | --- | --- |
| `activity.controller.js` | `getMonthlyActivity` | Queries `Journal`, `Task`, `Expense`, and `Note` for a given `year` and `month` (defaults to current UTC month), groups entries into `activities["YYYY-MM-DD"] = { journals, tasks, expenses, notes }`, and returns monthly `counts`. Uses a local `safeDecrypt()` helper. |
| `auth.controller.js` | `register`, `verifyEmailOtp`, `reserveUsername`, `login`, `logout`, `sendOtp`, `getMe`, `profile`, `editProfile`, `changePassword`, `resetPassword`, `setNewPassword`, `deleteUser`, `activateAccount`, `getAppLockStatus`, `setAppLock`, `verifyAppLock`, `toggleAppLock`, `updateAppLockSettings`, `removeAppLock`, `forgotAppLock` | Full identity lifecycle: user signup & OTP email, JWT issuance (`1h` access, `7d` refresh cookies), token blacklisting on logout, silent access-token refresh inside `getMe`, profile CRUD, password changes/resets (`15m` reset JWT), soft-delete/deactivation & reactivation, and MongoDB-backed 4-digit App Lock management & recovery. |
| `expense.controller.js` | `addExpense`, `getAllExpenses`, `getExpenseSummary`, `getExpenseById`, `editExpense`, `deleteExpense` | CRUD for expenses and income. Supports filtering by `type`, `category`, `search` (case-insensitive regex across `title`, `note`, `category`), `startDate`/`endDate`, and pagination. `getExpenseSummary` aggregates annual totals, net savings, sorted category percentages, 12-month expense/income arrays, and the 6 most recent transactions. |
| `journal.controller.js` | `addJournal`, `getJournal`, `getLastJournal`, `editJournal`, `deleteJournal`, `getAll` | CRUD and paginated retrieval (`skip`, `limit`) for user journals. Encrypts `title` and `content` per user via `encrypt(value, user._id)` before saving and decrypts via `decrypt(value, user._id)` on read. `getLastJournal` computes `wordCount` and formats the display date. |
| `note.controller.js` | `addNote`, `getNote`, `editNote`, `deleteNote`, `getAll` | CRUD and paginated retrieval for quick notes. *(Note: calls `encrypt`/`decrypt` without `userId`, and `editNote` has a lowercase `note.findOne` reference bug.)* |
| `task.controller.js` | `addTask`, `editTask`, `deleteTask`, `getTask`, `getAll`, `toggleTask` | CRUD, status toggling, and sorted pagination (`dueDate`, `startingTime`) for tasks. Computes `duration` in minutes from `startingTime`/`endingTime` (`HH:mm`). *(Note: calls `encrypt`/`decrypt` without `userId`, and `deleteTask`/`getTask`/`toggleTask` omit `return` after sending `400` on missing tasks.)* |

---

### 2.5 `backend/src/helper/`

Reusable cryptographic and token-generation helpers.

| File | Exports | Description |
| --- | --- | --- |
| `getOTP.js` | `default getOtp()` | Uses `crypto.randomInt(100000, 999999).toString()` to generate a cryptographically random 6-digit OTP string. |
| `hashing.helper.js` | `{ encrypt, decrypt }` | Implements **AES-256-GCM** authenticated encryption with per-user key derivation via **HKDF-SHA256**. Validates that `CRYPTO_SECRET_KEY` is a 64-char hex string (32 bytes), uses `userId` as salt and `"LifeSync-journal-encryption-v1"` as info, generates a random 12-byte IV per encryption, and serializes output as `v1:<ivHex>:<cipherHex>:<authTagHex>`. |

---

### 2.6 `backend/src/middleware/`

Cross-cutting Express middleware for error handling, authentication, validation, and rate limiting.

| File | Description |
| --- | --- |
| `AppError.middleware.js` | Custom `AppError` subclass of `Error` carrying `statusCode`, `isOperationalError`, `success: false`, and stack trace capture. |
| `globalRateLimit.middleware.js` | Global `express-rate-limit` instance limiting each IP to **30 requests per minute**. |
| `isUserLogin.middleware.js` | Authentication guard reading `accessToken`/`refreshToken` from cookies or `Authorization`/`x-refresh-token` headers, rejecting tokens found in `BlackList`, verifying JWT signature, loading `User` (excluding `password`), verifying `isAccountActive`, and attaching `req.user`. |
| `validate.middleware.js` | Runs `validationResult(req)` from `express-validator`; passes through when valid or throws `AppError(400, firstErrorMessage, false)`. |

#### `backend/src/middleware/auth/`
| File | Exports | Limits |
| --- | --- | --- |
| `authRateLimit.middleware.js` | `loginLimiter`, `registerLimiter`, `usernameLimiter`, `logoutLimiter`, `otpLimiter`, `changePasswordLimit`, `resetPassword` | `login`/`logout`: 10 / 24h · `register`: 6 / 2h · `username`: 100 / `10*10*1000` ms (100s) · `otp`: 6 / 24h · `changePassword`: 2 / 24h · `resetPassword`: 4 / 24h |

#### `backend/src/middleware/features/`
| File | Exports | Limits |
| --- | --- | --- |
| `featureRateLimiter.middleware.js` | `default featureRateLimiter` | 50 requests / 2 minutes per IP (applied to journal, note, task, expense, and activity routes). |
| `journalRateLimiter.middleware.js` | `default journalRateLimiter` | 100 requests / 15 minutes per IP (applied to `GET /api/v1/journal/last`). |

---

### 2.7 `backend/src/models/`

Mongoose 9 schemas and compiled models organized into `auth/` and `features/`.

#### `backend/src/models/auth/`
| File | Model | Key Fields & Features |
| --- | --- | --- |
| `user.model.js` | `User` | `name`, `username` (unique, indexed, regex validated), `gender` (`male`/`female`/`other`), `email` (unique, immutable, indexed), `isEmailVerified`, `emailVerifyToken` + expiry, `password` (bcrypt hashed in `pre("save")`), `userVerifyToken` + expiry, `profilePic` (default Unsplash vector avatar), `profession` (19 enums), `bio`, `goals`, `appLanguage` (`"en"`), `appLock` (`isLockEnabled`, `passcode`, `autoLock` enum), `isAccountActive`, `deleteIn` (TTL index). Instance methods: `comparePassword`, `comparePasscode`, `verifyEmailToken`. |
| `blackListToken.model.js` | `BlackList` | Stores revoked `accessToken` and `refreshToken` strings with `expiresAt` TTL index (defaults to 7 days). |
| `reserveUsername.model.js` | `ReserveUsername` | Temporarily holds a `username` with `expireAt` TTL index (1 hour from creation). |

#### `backend/src/models/features/`
| File | Model | Key Fields & Features |
| --- | --- | --- |
| `journal.model.js` | `Journal` | `title` (encrypted string), `content` (encrypted string), `mood`, `tags`, `userId` (`ObjectId` ref `User`, indexed), `deleteIn` (TTL index), `timestamps`. |
| `note.model.js` | `Note` | `title`, `content`, `tag` (default `"Ideas"`), `userId` (indexed ref `User`), `deleteIn` (TTL index), `timestamps`. |
| `task.model.js` | `Task` | `type` (`task`/`inbox`), `task`, `note`, `category` (default `"Work"`), `time` (default `"Today"`), `dueDate`, `startingTime` (required `Date`), `endingTime` (required `Date`), `duration` (required `String`), `priority` (`low`/`medium`/`high`), `status` (`Boolean`, default `false`), `userId` (indexed ref `User`), `deleteIn` (TTL index), `timestamps`. |
| `expense.model.js` | `Expense` | Defines 40 category constants (`expenseList`). Fields: `title`, `type` (`expense`/`income`), `category` (default `"others"`), `note`, `amount` (`min: 0`), `date` (default `Date.now`), `userId` (indexed ref `User`), `deleteIn` (TTL index), `timestamps`. |

---

### 2.8 `backend/src/routes/`

Express routers wiring rate limiters, `isUserLogin`, validators, `validate`, and `wrapAsync(controller)`.

| File | Mounted At | Purpose |
| --- | --- | --- |
| `auth.routes.js` | `/api/v1/auth` and `/auth` | 14 authentication/profile/account routes + 7 `/app-lock/*` routes. |
| `journal.routes.js` | `/api/v1/journal` | CRUD routes plus `GET /last` (uses `journalRateLimiter`). |
| `note.routes.js` | `/api/v1/note` | CRUD routes (reuses `createJournalValidator` as `createNoteValidator`). |
| `task.routes.js` | `/api/v1/task` | CRUD routes plus `PATCH /:taskId` for toggling task completion. |
| `expense.routes.js` | `/api/v1/expense` | Protected via `router.use(featureRateLimiter, isUserLogin)`. CRUD plus `GET /summary`. |
| `activity.routes.js` | `/api/v1/activity` | Protected via `router.use(featureRateLimiter, isUserLogin)`. Exposes `GET /month`. |

---

### 2.9 `backend/src/services/`

External service integrations.

| File | Exported Functions | Description |
| --- | --- | --- |
| `email.services.js` | `sendEmail`, `sendResetPasswordEmail`, `sendOTP` | Configures Nodemailer SMTP transport from `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE`, `EMAIL_USER`, `EMAIL_PASS`, and `EMAIL_FROM`. Sends styled HTML + plain-text emails for link verification (`BACKEND_URL/auth/verify-email`), password reset (`BACKEND_URL/api/v1/auth/set-password`, 10-min message), and 6-digit OTP verification. |

---

### 2.10 `backend/src/utils/`

Shared utilities and `express-validator` validation rule arrays.

| File | Purpose |
| --- | --- |
| `wrapAsync.utils.js` | Higher-order wrapper catching rejected promises from async route handlers and forwarding them to Express `next(err)`. |
| `mongooseId.validator.js` | Exports `getJournalValidator`, `getNoteValidator`, and `getTaskValidator` validating `:journalId`, `:noteId`, and `:taskId` route params as valid MongoDB ObjectIds. |

#### `backend/src/utils/auth/`
| File | Validates |
| --- | --- |
| `activeAccount.validator.js` | `loginId` (email or username) and strong `password` for account reactivation. |
| `changePassword.validator.js` | `oldPassword` and `newPassword` (complexity regex enforcing upper, lower, digit, and special char). |
| `editProfileValidator.js` | Profile fields including `name`, `profession` (19 enums), `gender` (`male`/`female`/`other`), etc. |
| `email.validator.js` | `email` format, length (4–80), and normalization. |
| `login.validators.js` | `loginId` (email or username, escaped, length 3–50) and non-empty `password`. |
| `otp.validator.js` | `otp` must be exactly 6 numeric digits. |
| `passwordValidator.js` | Strong `password` check (length 6–100, upper, lower, digit, special char). |
| `register.validators.js` | Registration payload (`name`, `username`, `email`, `password`, `confirmPassword`, `gender`, `profession`). |
| `resetPassword.validator.js` | `?token=` query param, `newPassword`, and `confirmNewPassword`. |
| `username.validator.js` | `username` length (4–90), alphanumeric + underscore. |

#### `backend/src/utils/journal/`
| File | Validates |
| --- | --- |
| `createJournal.validator.js` | `title` (1–120 chars, required) and `content` (required, non-empty). Also reused by `note.routes.js`. |

#### `backend/src/utils/task/`
| File | Validates |
| --- | --- |
| `taskForm.validator.js` | `title` (3–80 chars), optional `note` (max 100 chars), ISO-8601 `dueDate`, `HH:mm` `startingTime` & `endingTime`, optional `priority` (`low`/`medium`/`high`), optional boolean `status`. |

---

## 3. Frontend (`/frontend`)

### 3.1 Frontend Root Configuration & Entry

| File | Description |
| --- | --- |
| `frontend/index.html` | HTML5 SPA entry document with `<div id="root">`, `LifeSync` title, meta description, and module script `/src/main.jsx`. *(Favicon currently references `./src/assets/logo.png`, while `logo.jpeg` exists in `src/assets/`.)* |
| `frontend/package.json` | Defines React 19, Vite 8, Tailwind CSS v4, Redux Toolkit, React Router DOM v7, Axios, Lucide React, ESLint 10, and scripts (`dev`, `build`, `lint`, `preview`). |
| `frontend/package-lock.json` | Locked npm dependency tree for reproducible frontend installs. |
| `frontend/vite.config.js` | Registers `@vitejs/plugin-react` and `@tailwindcss/vite`, and proxies `/api` requests to `http://localhost:8080` during development. |
| `frontend/eslint.config.js` | ESLint 10 flat config ignoring `dist/`, enabling JS recommended rules, `react-hooks`, and `react-refresh` for `**/*.{js,jsx}`. |
| `frontend/.env` | Frontend env config defining `VITE_API_URL`. |
| `frontend/README.md` | Default React + Vite template README. |
| `frontend/package_info.txt` | Text copy of `frontend/package.json`. |

---

### 3.2 `frontend/src/` Root Files

| File | Description |
| --- | --- |
| `main.jsx` | Mounts `<App />` into `#root` via `createRoot` and imports `./index.css`. (`StrictMode` is currently commented out.) |
| `App.jsx` | Root provider stack wrapping `<RouterProvider router={router} />` inside Redux `<Provider store={store}>`, `<ThemeProvider>`, and `<LockProvider>`. |
| `index.css` | Loads Google Fonts (`DM Sans`, `Marcellus`, `Marcellus SC`), initializes Tailwind CSS v4 (`@import "tailwindcss"`), declares `@custom-variant dark` supporting both `[data-theme="dark"]` and `.dark`, defines `@theme` font/color tokens, base body styles, custom scrollbar, `.animate-float`, and the preserved original floating bottom navigation dock styles (`.bottom-nav`, `.nav-item`, `.nav-divider`, `@keyframes nav-pulse`). |
| `journal.css` | Preserved dedicated Apple Journal stylesheet (`jnl-*` selectors) providing layout, sidebar, timeline cards, editor/reader views, mood chips, lock box, responsive breakpoints, and dark mode overrides. Imported directly by `JournalPage.jsx`. |

---

### 3.3 `frontend/src/api/`

Axios HTTP client and typed-by-convention API wrapper modules for every backend domain.

| File | Exports | Endpoints Called |
| --- | --- | --- |
| `apiClient.js` | `default apiClient` | Axios instance with `baseURL: import.meta.env.VITE_API_URL || "/api/v1"`, `withCredentials: true`, `timeout: 10000`, JSON headers. |
| `auth.api.js` | `authApi` | `login`, `register`, `getMe`, `getProfile`, `logout`, `getAppLockStatus`, `setAppLock`, `verifyAppLock`, `toggleAppLock`, `updateAppLockSettings`, `removeAppLock`, `forgotAppLock` under `/auth/*`. |
| `journal.api.js` | `journalApi` | `getLastJournal`, `getAllJournals`, `getJournal`, `addJournal`, `editJournal`, `deleteJournal` under `/journal/*`. |
| `note.api.js` | `noteApi` | `getNotes`, `createNote`, `updateNote`, `deleteNote` under `/notes/*`. *(Mismatch with backend `/api/v1/note`.)* |
| `task.api.js` | `taskApi` | `getTasks`, `createTask`, `updateTask`, `deleteTask`, `clearCompleted` under `/tasks/*`. *(Mismatch with backend `/api/v1/task`.)* |
| `expense.api.js` | `expenseApi` | `getExpenses`, `getSummary`, `getExpense`, `addExpense`, `updateExpense`, `deleteExpense` under `/expense/*`. |
| `activity.api.js` | `activityApi` | `getMonthlyActivity(year, month)` calling `GET /activity/month`. |

---

### 3.4 `frontend/src/app/`

Application-level routing setup.

| File | Description |
| --- | --- |
| `app.routes.jsx` | Creates the React Router v7 browser router with public routes (`/login`, `/signup`), nested protected layout (`Protected` → `AppLayout`) hosting `/` (`DashboardPage`), `/journal` (`JournalPage`), `/expenses` (`ExpensesPage`), `/calendar` (`CalendarPage`), placeholder `/tasks`, `/notes`, `/profile` headings, and a `*` 404 fallback. |

---

### 3.5 `frontend/src/assets/`

Static bundled media assets.

| File | Description |
| --- | --- |
| `logo.jpeg` | LifeSync brand logo image asset. |

---

### 3.6 `frontend/src/common/`

Persistent global chrome rendered inside `AppLayout`.

| File | Description |
| --- | --- |
| `Nav.jsx` | Fixed glassmorphic topbar containing the LifeSync brand link, search input, App Lock quick button (opens setup, locks app, or opens settings), Light/Dark theme toggle, and user profile avatar dropdown (showing initials or `profilePic` with fallback) with lock settings and logout action. |
| `Sidebar.jsx` | Original floating dark pill bottom navigation dock (`.bottom-nav`) with 7 Lucide icon buttons (`Home`, `Calendar`, `Journal`, `Expenses`, `Tasks`, `Notes`, `Profile`), vertical dividers, and active amber glowing elevated state. |

---

### 3.7 `frontend/src/components/` (Shell & Guards)

Top-level layout and route guard components.

| File | Description |
| --- | --- |
| `AppLayout.jsx` | Authenticated page wrapper rendering ambient blurred backdrop blobs, `<Nav />`, centered `<Outlet />` container, `<Sidebar />`, and all 4 App Lock overlay components (`LockScreen`, `LockSetupModal`, `LockSettingsModal`, `LockForgotModal`). |
| `Protected.jsx` | Auth gate component calling `authApi.getMe()` if Redux `user` is empty. Displays an animated loading splash while `authLoading` is `true`, redirects unauthenticated visitors to `/login`, and renders `<Outlet />` when authenticated. |

---

### 3.8 `frontend/src/components/calendar/`

Modular UI components powering `CalendarPage.jsx` (pure Tailwind CSS).

| File | Responsibility |
| --- | --- |
| `CalendarHeader.jsx` | Hero header with badge, gradient title, "Today" jump button, and manual refresh button with spin state. |
| `CalendarPulseStats.jsx` | Monthly summary strip displaying counts for Journals Written, Tasks Scheduled, Expenses Tracked, and Notes Jotted with color-coded pulse dots. |
| `CalendarGrid.jsx` | Interactive month navigation header (`ChevronLeft`/`ChevronRight`), weekday labels, grid rendering `CalendarDayCell` items, and category legend. |
| `CalendarDayCell.jsx` | Individual calendar day tile showing today ring, selected gradient, event count badge, Sunday styling, and activity dots (journal, task, expense, note). |
| `ActivityInspector.jsx` | Side panel displaying all activities for the selected date with type filter tabs and empty-state navigation shortcuts. |
| `ActivityItem.jsx` | Renders a single activity card tailored to `journal`, `task` (with completion toggle checkbox), `expense`, or `note`, with quick route links. |

---

### 3.9 `frontend/src/components/dashboard/`

Modular two-page grid powering `DashboardPage.jsx` (pure Tailwind CSS).

| File | Responsibility |
| --- | --- |
| `Page1.jsx` | Top 12-column responsive layout pairing `LeftSidePage1` (6 cols) and `RightSidePage1` (6 cols). |
| `Page2.jsx` | Bottom 12-column responsive layout pairing `LeftSidePage2` (7 cols) and `RightSidePage2` (5 cols). |
| `LeftSidePage1.jsx` | Interactive mini monthly calendar card with date selection and quick navigation shortcut pills to Calendar, Journal, Expenses, etc. |
| `RightSidePage1.jsx` | 2×2 KPI stat grid (`Entries`, `Expenses`, `Completed`, `Notes` — currently static placeholder values) and a paginated SVG line/area activity chart. |
| `LeftSidePage2.jsx` | Tasks checklist panel with filter tabs, completion progress bar, toggle/delete/clear-completed actions, backend sync via `taskApi`, and `localStorage` fallback (`lifesync_tasks`). |
| `RightSidePage2.jsx` | Right-column stack composing `QuickNotes` and `LastJournalCard`. |
| `QuickNotes.jsx` | Quick memos card with tag badges (`Life`, `Reading`, `Ideas`, `Work`, `Personal`), inline note composer form, delete button, syncing indicator, `noteApi` sync, and `localStorage` fallback (`lifesync_notes`). |
| `LastJournalCard.jsx` | Editorial quote-style card previewing the user's latest journal entry (`wordCount`, `mood`, `tag`, link to `/journal`), synced via `journalApi.getLastJournal()` with `localStorage` fallback (`lifesync_last_journal`). |

---

### 3.10 `frontend/src/components/expenses/`

Modular financial dashboard components powering `ExpensesPage.jsx` (pure Tailwind CSS).

| File | Responsibility |
| --- | --- |
| `ExpenseHeader.jsx` | Gradient hero banner with badge and "+ Add Transaction" CTA button. |
| `ExpenseMetrics.jsx` | 4-column summary cards for Net Balance, Total Inflow, Total Outflow, and Savings Ratio (with visual progress bar). |
| `CategoryBreakdown.jsx` | Top expenditure streams list with color-coded bars, totals, and percentage shares. |
| `ExpenseFilterBar.jsx` | Filter bar combining transaction type tabs (`All`, `Expenses`, `Income`) with counts, live search input, and category dropdown. |
| `ExpenseList.jsx` | Renders mapped `ExpenseItem` rows or a friendly empty state when filters return no results. |
| `ExpenseItem.jsx` | Single transaction row showing category emoji icon box, title/note, formatted INR (`en-IN`) amount, date, and hover edit/delete buttons. |
| `ExpenseModal.jsx` | Add/Edit transaction modal supporting expense/income toggle, quick preset amount pills (`100`, `500`, `1000`, `2500`, `5000`), category selector, date picker, optional note, and loading state. |

---

### 3.11 `frontend/src/components/lock/`

Modular App Lock UI overlays mounted globally inside `AppLayout.jsx` (pure Tailwind CSS).

| File | Responsibility |
| --- | --- |
| `LockScreen.jsx` | Fullscreen PIN unlock overlay with numeric keypad, keyboard entry support, shake error animation, unlock success feedback, and "Forgot passcode?" trigger. |
| `LockSetupModal.jsx` | Two-step 4-digit PIN creation/confirmation modal synced to backend via `LockContext.setPasscode`. |
| `LockSettingsModal.jsx` | Security control modal allowing users to toggle App Lock on/off, lock immediately, change auto-lock timeout (`immediately`, `1m`, `5m`, `tabSwitch`, `never`), open setup/recovery modals, or remove the passcode after verification. |
| `LockForgotModal.jsx` | Recovery modal authenticating the user's account password via `POST /auth/app-lock/forgot` to either remove the PIN or set a new 4-digit PIN. |

---

### 3.12 `frontend/src/context/`

React Context providers managing cross-app theme and lock state.

| File | Exports | Responsibility |
| --- | --- | --- |
| `ThemeContext.jsx` | `ThemeProvider`, `useTheme` | Persists `"light"`/`"dark"` theme in `localStorage` (`lifesync_theme`), respects `prefers-color-scheme` on first visit, and toggles both `data-theme="dark"` and `.dark` class on `<html>`. |
| `LockContext.jsx` | `LockProvider`, `useLock` | Syncs App Lock status/settings with backend (`/auth/app-lock/*`), tracks session unlock state in `sessionStorage` (`lifesync_session_locked`), exposes modal visibility states and lock CRUD/recovery methods, and enforces inactivity & tab-visibility (`visibilitychange`) auto-locking. |

---

### 3.13 `frontend/src/pages/`

Route-level container pages orchestrating data fetching, state, and modular components.

| File | Lines | Responsibility |
| --- | --- | --- |
| `DashboardPage.jsx` | 11 | Composes `Page1` and `Page2` inside a vertical gap container. |
| `CalendarPage.jsx` | 163 | Manages current month, selected date, activity filter, fetches monthly activity from `activityApi.getMonthlyActivity`, supports task toggling via `taskApi`, and renders `CalendarHeader`, `CalendarPulseStats`, `CalendarGrid`, and `ActivityInspector`. |
| `ExpensesPage.jsx` | 325 | Defines the 13 UI categories and fallback initial data, manages CRUD operations, toast feedback, search/category/type filtering, financial metric calculations, and composes all 7 `components/expenses/` components. |
| `JournalPage.jsx` | 1325 | Complete preserved Apple Journal UI styled by `journal.css`. Integrates with Redux `journalSlice`, `journalApi`, and `useLock()` for writing/reading modes, prompt suggestions, mood selection, search/filtering, streaks, pagination, delete confirmation, and sidebar lock controls. |

---

### 3.14 `frontend/src/pages/auth/`

Public authentication pages (styled with pure Tailwind CSS).

| File | Description |
| --- | --- |
| `Login.jsx` | Login form supporting email or username (`loginId`) and password with show/hide toggle, error display, Redux `setUser` dispatch, App Lock status sync (`syncLockStatusFromBackend`), and auto-redirect to `/` if already signed in. |
| `Register.jsx` | Registration form collecting `name`, `username`, `email`, `password`, `confirmPassword`, `gender`, and `profession` (9 UI options), submitting to `authApi.register`, updating Redux `auth` state, and redirecting to `/`. |

---

### 3.15 `frontend/src/store/`

Global state management powered by **Redux Toolkit**.

| File | Responsibility |
| --- | --- |
| `store.js` | Configures Redux store combining `auth` (`authReducer`) and `journal` (`journalReducer`). |
| `features/authSlice.jsx` | State: `user`, `loading`, `authLoading`, `error`, `accessToken`, `toast`. Actions: `setUser`, `setLoading`, `setError`, `setAccessToken`, `setToast`, `setAuthLoading`, `logoutUser`. |
| `features/journalSlice.js` | State: `journals`, `lastJournal`, `currentJournal`, `loading`, `saving`, `deleting`, `error`, `skip`, `hasMore`. Actions: `setJournals`, `appendJournals`, `setLastJournal`, `setCurrentJournal`, `addJournal`, `updateJournal`, `removeJournal`, `setLoading`, `setSaving`, `setDeleting`, `setError`, `setSkip`, `setHasMore`, `resetJournals`. |

---

## 4. Client Storage Keys Reference

| Storage | Key | Managed By | Purpose |
| --- | --- | --- | --- |
| `localStorage` | `lifesync_theme` | `ThemeContext.jsx` | Persists `"light"` or `"dark"` mode preference. |
| `localStorage` | `lifesync_tasks` | `LeftSidePage2.jsx` | Offline/fallback cache of dashboard tasks. |
| `localStorage` | `lifesync_notes` | `QuickNotes.jsx` | Offline/fallback cache of dashboard quick notes. |
| `localStorage` | `lifesync_last_journal` | `LastJournalCard.jsx` | Cached latest journal entry preview. |
| `sessionStorage` | `lifesync_session_locked` | `LockContext.jsx` | Tracks whether the current browser tab session is locked (`"true"`/`"false"`). |

---

## 5. Mongoose Collections & TTL Indexes

| Model | Scope | Indexed / TTL Fields |
| --- | --- | --- |
| `User` | Auth | `username` (unique), `email` (unique, immutable), `deleteIn` (TTL `expireAfterSeconds: 0`) |
| `BlackList` | Auth | `expiresAt` (TTL `expires: 0`, default 7 days) |
| `ReserveUsername` | Auth | `expireAt` (TTL `expires: 0`, default 1 hour) |
| `Journal` | Feature | `userId` (indexed), `deleteIn` (TTL `expireAfterSeconds: 0`) |
| `Note` | Feature | `userId` (indexed), `deleteIn` (TTL `expireAfterSeconds: 0`) |
| `Task` | Feature | `userId` (indexed), `deleteIn` (TTL `expireAfterSeconds: 0`) |
| `Expense` | Feature | `userId` (indexed), `deleteIn` (TTL `expireAfterSeconds: 0`) |
