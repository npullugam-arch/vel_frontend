# Veltrixis — Web Application

React frontend for an education, internship, event, and project collaboration platform.

[Website](https://www.veltrixis.co/) · [Vercel URL](https://vel-frontend.vercel.app/) · [Backend source](https://github.com/npullugam-arch/vel_backend)

## Features

- Public internship, event, and project listings with registration flows.
- Contact inquiries and public program information.
- Admin authentication and dashboards for registrations, payments, contacts, and QR configuration.
- Public policy pages, page metadata, robots directives, and a sitemap.

## Stack

React 18, React Router 6, Vite 5, JavaScript, and CSS. Vercel routing is configured in `vercel.json`.

## Run locally

Use Node.js and npm compatible with Vite 5.

```bash
npm ci
npm run dev
```

Open http://127.0.0.1:3000. For a local backend, set `VITE_API_BASE_URL=http://localhost:8080/api` in an untracked `.env.local` before starting Vite.

The API client in `src/api/api.js` currently uses `https://vel-backend-55nl.onrender.com/api` by default. The environment override applies in development; production builds use the configured Render URL. Use your own backend when testing writes.

## Build and checks

```bash
npm run build
node --test tests/programDetails.test.js
node tests/publicPages.mjs
npm run preview
```

These are repository commands, not a claim that the checks pass in every environment.

## Source layout

| Path | Responsibility |
|---|---|
| `src/pages/` | Public and admin routes |
| `src/components/` | Shared UI and registration components |
| `src/api/` | Backend requests |
| `src/context/` | Authentication state |
| `src/data/` | Business details, policies, and program disclosures |
| `tests/` | Program and public-page checks |

See [KYC-SETUP.md](KYC-SETUP.md) for website verification and deployment notes.

## Related repositories

- [vel_frontend](https://github.com/npullugam-arch/vel_frontend): separate React web application.
- [vel_backend](https://github.com/npullugam-arch/vel_backend): separate Spring Boot API.
- [Veltrixis](https://github.com/npullugam-arch/Veltrixis) and [Veltrixis_backend](https://github.com/npullugam-arch/Veltrixis_backend): earlier combined source trees.
