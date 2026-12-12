# MasterHub

**MasterHub** is a full-stack online platform designed to connect clients with service providers and simplify the process of finding and offering household services. It enables clients to discover services, post job requests, while providers can showcase their skills, publish service listings, and apply for available jobs.

The platform promotes transparent and direct collaboration between clients and service providers, eliminating unnecessary intermediaries. To enhance trust and credibility, MasterHub also includes Stripe-powered identity verification, allowing users to verify their identity and display a verification badge on their profiles. Additional features include an intuitive interface, flexible service discovery, and an administrative panel for managing users and platform content.

Built with React, Node.js, Express.js, and MongoDB.

**Live:** (frontend) · (backend API) — both hosted on [Render](https://masterhub-frontend.onrender.com/).

---

## Tech stack

### Frontend (`client/`)
- **React 18** + **Vite 5** (`@vitejs/plugin-react`)
- **React Router v6** for routing
- **TanStack React Query v4** for server state
- **MUI 7** (`@mui/material`, `@mui/icons-material`) + **Sass**
- **i18next** / **react-i18next** (English + Ukrainian, JSON translation files loaded from `public/locales`)
- **Axios** for HTTP requests
- **Stripe.js** (`@stripe/stripe-js`, `@stripe/react-stripe-js`) for card/identity verification
- **lucide-react** icons, **react-slick** carousels

### Backend (`api/`)
- **Node.js** + **Express 4**
- **MongoDB** via **Mongoose 6** (hosted on **MongoDB Atlas** in production)
- **JWT** (`jsonwebtoken`) authentication via an httpOnly cookie
- **bcrypt** for password hashing
- **Stripe** (Node SDK) for identity/card verification (setup intents + webhook)
- **cors**, **cookie-parser**, **dotenv**

### Testing
- **Vitest** as the test runner on both sides (reuses the existing Vite config on the frontend; zero-config native ESM on the backend)
- **Backend:** Supertest (HTTP assertions against the Express app, in-process) + `mongodb-memory-server` (a real, ephemeral MongoDB per test run — no network, no shared state) + `@vitest/coverage-v8`
- **Frontend:** React Testing Library + `@testing-library/user-event` + `jest-dom` matchers + MSW (Mock Service Worker, intercepts network requests at the HTTP layer so components run against real `axios`/React Query code)

### 1. Clone and install
The frontend and backend are independent npm projects — install each separately:

```bash
git clone <this-repo-url>
cd MasterHub

cd api && npm install
cd ../client && npm install
```

### 2. Run it
In two terminals:

```bash
# backend - http://localhost:8800
cd api && npm start

# frontend - http://localhost:5173
cd client && npm run dev
```

## Features
- **User authentication:** register as a tasker or client, log in (tasker, client, or admin), JWT session via httpOnly cookie.
- **Gigs:** sellers create fixed-price or negotiable service listings; browse/filter/search by category, price, and language.
- **Jobs:** clients post jobs; taskers browse and apply with a cover letter/proposed price; clients accept or decline applications.
- **Orders:** clients order a gig; taskers mark orders complete; either side can view their order history.
- **Reviews:** clients review a gig after working with a tasker; like/dislike other reviews.
- **Identity verification:** taskers verify a payment method via Stripe (test mode) to earn a verified badge.
- **Admin panel:** view/block/unblock users, delete any gig.
- **Internationalization:** English and Ukrainian, switchable at runtime.
