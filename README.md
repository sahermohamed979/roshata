# Roshteh — Offline-First Prescription Platform for Clinics

Roshteh (روشتة) is a clinic prescription app for doctors. It searches a local medicine
database, builds and prints prescriptions, and keeps working when the connection drops.

**Live demo:** https://roshata.vercel.app

## Features

- **Medicine search that works offline** — Arabic, English, active ingredient, strength and barcode search over a local medicine index.
- **Prescription builder** — add, edit and remove medicines, with per-medicine dosage and instructions.
- **Print-ready output** — A4 and A5, single or double sided, Arabic and mixed-language prescriptions, plus PDF export.
- **Template builder** — clinic logo, doctor details, an advanced editor with undo/redo and a default template.
- **Offline-first data** — Dexie (IndexedDB) keeps the working set on the device and syncs with the server when the connection returns, including interrupted downloads and version mismatches.
- **Bilingual UI** — Arabic RTL and English through `next-intl`.

## Tech stack

| Area | Technology |
| --- | --- |
| App | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui, Base UI |
| Data and forms | TanStack Query, Zustand, React Hook Form, Zod |
| Local storage | Dexie (IndexedDB) |
| Auth and backend | NextAuth, Postgres (`pg`), Socket.IO client |
| i18n | next-intl (Arabic / English) |

## Getting started

```bash
npm install
cp .env.example .env
npm run dev
```

Open http://localhost:3000. The required variables (`API_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`) are documented in `.env.example`.

## Tests

```bash
npm test
```

`tests/` holds nine suites built with Node's test runner, covering medicine search, prescriptions, printing, templates, the backend layer, offline sync and production checks. The cases they come from are written up in [`test-plan.md`](./test-plan.md).

## License

No license file yet. All rights reserved.
