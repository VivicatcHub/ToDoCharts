# ToDoCharts

[![CI](https://github.com/VivicatcHub/ToDoCharts/actions/workflows/ci.yml/badge.svg)](https://github.com/VivicatcHub/ToDoCharts/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/license-Vivicaty-blue)](LICENSE.md)

A habit tracker with a monthly grid, a daily progress chart and per-habit stats. Data stays in your browser (`localStorage`), with an optional Google Drive backup.

**Live:** https://to-do-charts.vercel.app

<p align="center">
  <img src="docs/screenshots/desktop.png" alt="Desktop view: stats, daily progress chart and month grid" width="72%">
  &nbsp;
  <img src="docs/screenshots/mobile.png" alt="Mobile view: single-day checklist" width="22%">
</p>

## Features

- 📅 **Month grid** with weekly color bands and a tristate box per habit and day (done → failed → skipped)
- 📈 **Daily progress chart** and per-day / per-habit percentages
- 🔁 **Recurrence**: every day, every N days or specific weekdays, with start and optional end dates
- 📱 **Responsive**: full month on desktop, single-day view on mobile, optional split view
- ☁️ **Google Drive backup**: one JSON file in your Drive, synced automatically

## Getting started

**Prerequisites:** Node.js 20 or newer, npm.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

| Command         | What it does               |
| --------------- | -------------------------- |
| `npm run dev`   | start the dev server       |
| `npm run build` | production build           |
| `npm run start` | serve the production build |
| `npm run lint`  | run ESLint                 |

### Configuration

Create a `.env.local` file at the repo root:

```bash
NEXT_PUBLIC_GOOGLE_DRIVE_CLIENT_ID=<your Google OAuth client ID>
```

> [!NOTE]
> This variable is only needed for the Google Drive backup. Without it, the app works normally and the Drive card shows "Unavailable".
> Create the client ID in the [Google Cloud console](https://console.cloud.google.com/apis/credentials) (type "Web application", with your site and `http://localhost:3000` as authorized JavaScript origins) and enable the Google Drive API.

## Project structure

| Path          | Content                                                                    |
| ------------- | -------------------------------------------------------------------------- |
| `app/`        | Next.js App Router entry (`layout.tsx`, `page.tsx`, `globals.css`)         |
| `components/` | UI components; `App.tsx` holds all state and is rendered client-only       |
| `lib/`        | pure date / habit logic, the `localStorage` hook and the Google Drive sync |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
