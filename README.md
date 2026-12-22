# ESI Calendar

A timetable app for ESI Algiers that lets students check classroom, group, and teacher schedules online and keep a synced copy available offline.

[Web app](https://esi-calendar-ashy.vercel.app) | Android via Capacitor

![ESI Calendar preview](public/og.png)

## Overview

ESI Calendar brings the school's scattered Google Calendars into one mobile-first interface. Students can browse schedules by classroom or by group, search teachers, inspect individual sessions, and sync the calendars they need for offline use.

The app started as a collaborative side project while waiting for exam consultations. The web build is deployed on Vercel; the repository also contains a generated Android shell under `android/`.

## Features

- **Schedules by classroom or group:** switch between the two views, search the catalogue, and view schedules in the embedded Google Calendar for the selected classroom or group. Recent searches and the last selection are stored locally.
- **Offline schedule:** sync Google Calendar ICS feeds into an on-device database, then browse a weekly timetable grid when offline.
- **Teacher search:** search the synced database for a teacher and view their current or next week.
- **Session browser:** filter synced sessions, open a session detail sheet, and jump from a session to its teacher or group.
- **User-controlled sync:** choose a month or week range and optional year/cohort filter. Classrooms are always included, and sync is only started from the Sync screen.
- **Serverless web sync proxy:** production web builds fetch ICS feeds through a same-origin `/api/ics` endpoint on Vercel or Netlify, avoiding browser CORS restrictions.
- **Appearance and mobile support:** light/dark theme, online/offline schedule mode, safe-area spacing, pull-to-refresh, Android back-button handling, splash screen, and status-bar theming through Capacitor.
- **ETag-aware sync pipeline:** serial ICS fetches, `If-None-Match` reuse, recurrence expansion with `ical.js`, and full per-calendar replacement writes.

## Tech stack

- **UI:** React 18, Vite 7, Tailwind CSS 3, daisyUI 3, `react-icons`, `@fontsource/cairo`
- **Routing and state:** `wouter`, Zustand
- **Offline data:** `@capacitor-community/sqlite` on native, Dexie (IndexedDB) on web, `ical.js` for ICS parsing
- **Mobile shell:** Capacitor 7 with Android project checked in
- **Deployment:** Vercel (`api/ics.js`, `vercel.json`) and Netlify (`netlify/functions/ics.js`, `netlify.toml`)

## Project structure

```text
ESI-Calendar/
|-- src/
|   |-- App.jsx                 route shell and shared schedule state
|   |-- pages/                  Schedule, Teachers, Sessions, More, Sync, Help, About
|   |-- components/             timetable, search, navigation, dialogs, toasts
|   |-- services/               ICS parsing, sync pipeline, range/year helpers
|   |-- services/storage/       SQLite and Dexie adapters behind one facade
|   |-- store/                  Zustand app, sync, and toast stores
|   |-- data/data.js            classroom and group calendar catalogue
|   `-- utils/                  week, history, and Capacitor helpers
|-- api/ics.js                  Vercel serverless ICS proxy
|-- netlify/functions/ics.js    Netlify serverless ICS proxy
|-- android/                    Capacitor Android project
|-- resources/                  Capacitor icon and splash sources
|-- public/                     manifest, icons, preview image
|-- code_description.md         detailed implementation notes
`-- capacitor.config.json
```

## Getting started

Prerequisites: Node.js and npm. Android builds additionally require Android Studio and a configured Android SDK.

```bash
npm install
npm run dev
```

Other scripts from `package.json`:

```bash
npm run build       # production web build in dist/
npm run preview     # preview the production build locally
npm run lint        # ESLint
npm run cap:sync    # build web assets and sync the Android project
npm run cap:open:android
```

For the native Android workflow, run `npm run cap:sync` after web changes and open the generated project with Android Studio. The repository includes `android/`; the `@capacitor/ios` dependency and several iOS npm scripts exist, but an `ios/` native project is not checked in.

### How data is loaded

- The catalogue of classrooms and groups is static data in `src/data/data.js`. Calendar IDs are public Google Calendar IDs; if the school rotates or republishes a calendar, update the corresponding entry in that file.
- ICS URLs are derived from those IDs as `https://calendar.google.com/calendar/ical/<id>/public/basic.ics`.
- In development, Vite proxies `/ics/*` to Google Calendar. Native builds fetch directly. Production web builds use the same-origin `/api/ics?id=<calendar-id>` proxy provided for Vercel and Netlify.
- Web offline data is stored in IndexedDB through Dexie; native offline data is stored in SQLite through Capacitor. Sync is user-triggered from **More -> Sync**.

### Deployment notes

- **Vercel:** `vercel.json` builds with `npm run build`, publishes `dist/`, and rewrites non-`/api/*` routes to `index.html`. `api/ics.js` exposes the ICS proxy.
- **Netlify:** `netlify.toml` builds with `npm run build`, publishes `dist/`, routes `/api/ics` to `netlify/functions/ics.js`, and falls back to `index.html`.
- No API keys are required; sync depends on the target Google Calendars being publicly readable.

## Limitations

- Schedule accuracy depends on the calendar IDs in `src/data/data.js` and on the school keeping those Google Calendars public and up to date.
- Sync is manual and replaces stored sessions per calendar; there is no background sync.
- Offline features require at least one completed sync.
- Native iOS has not been set up in this repository.

## Credits

Originally built as a shared project with KEBIR Ahmed Rayane, as noted in the earlier README. Repository history also includes contributions from Marouane Benbetka and ELHart05. See the commit history for the full set of contributors.

## License

No license file is included. This is a collaborative project with multiple copyright holders, so a repository-wide license should only be added with the agreement of all contributors. Third-party dependencies remain under their respective licenses.
