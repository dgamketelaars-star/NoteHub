# NoteHub (Schrift)

**A calm, local-first digital organizer for your phone.**

Schrift brings agenda, to-dos, notes, ideas, a diary and birthdays together in one quiet app. It is
mobile-first, installable as a PWA, works offline and keeps all data on your own device: no
account, no backend, no tracking.

**Live demo:** [dgamketelaars-star.github.io/NoteHub](https://dgamketelaars-star.github.io/NoteHub/)
(the interface is in Dutch; everything you enter stays in your own browser).

<p align="center">
  <img src="docs/home.png" alt="Home screen with six colour-coded categories" width="200">
  &nbsp;
  <img src="docs/agenda.png" alt="Agenda grouped by day" width="200">
  &nbsp;
  <img src="docs/agenda-new.png" alt="Appointment parsed from free text, ready to confirm" width="200">
  &nbsp;
  <img src="docs/todo.png" alt="To-do list split into today, this week and anytime" width="200">
</p>
<p align="center"><sub>Screenshots with sample data.</sub></p>

## Features

- **Agenda with natural-language input.** Type an appointment the way you would say it, such as
  "volgende dinsdag om 14u30 kapper", and the app fills in the title, date and time for you to
  confirm or correct.
- **To-dos** in three buckets (today, this week, anytime), with attachments.
- **Notes and ideas** with search; notes can hold attachments (images get a thumbnail preview).
- **Diary** with entries grouped by date.
- **Birthdays** with optional unknown year of birth.
- **Backup and restore.** A full JSON export, including attachments, and import on another
  device, plus a visible reminder on the settings page to make backups.
- **Installable and offline.** Add it to the home screen; after the first load it works without
  a connection.
- **No hidden gestures.** Editing and deleting always use visible, labelled buttons.

## Technology

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript, Tailwind CSS v4 |
| Build | Vite, oxlint |
| Storage | IndexedDB through Dexie, with live queries (`dexie-react-hooks`) |
| Routing | React Router (`HashRouter`) |
| Offline / install | `vite-plugin-pwa` (Workbox service worker and web app manifest) |
| Hosting | GitHub Pages, deployed by GitHub Actions on every push to `main` |

## Design decisions

- **Local-first with IndexedDB.** Unlike `localStorage`, IndexedDB stores binary files
  (attachments) as real `Blob`s and scales with the app. Each category has its own table, and
  schema changes go through Dexie's versioned migrations, so existing data upgrades safely and a
  sync layer could be added later without a redesign.
- **Attachments in their own table**, linked to exactly one note or to-do via
  `ownerType` + `ownerId`.
- **HashRouter**, so the app runs from any static host without server-side rewrites for deep
  links.
- **One history entry per category.** Moving from Home into a category pushes a history entry;
  everything inside it (list, new, edit, detail, save, delete) replaces it. Both the system back
  button and the in-app back button therefore always return to Home in one step.
- **Own Dutch date and time parser** (`src/lib/agendaParser.ts`): a small regex-based parser for
  relative days ("morgen", "volgende dinsdag"), weekdays, "18 juli", numeric dates and time
  notations ("om 11 uur", "14u30"). No external library or AI service; the confirmation screen
  lets you correct anything before saving.

## Project structure

```
src/
  db.ts            Dexie schema and migrations
  lib/             date helpers, agenda parser, export/import, attachments
  components/      shared UI (Page, PageHeader, Fab, icons, notebook module, ...)
  routes/
    Home.tsx
    agenda/        list, new (with parser and confirmation), detail
    todo/
    notes/, ideas/ share one notebook component (notes support attachments)
    diary/
    birthdays/
    settings/      JSON export and import
```

## Running locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev        # development server
npm run build      # production build in dist/
npm run preview    # preview the production build
```

The build uses the base path `/NoteHub/` for GitHub Pages (see `vite.config.ts`).

## Known limitations

- The date parser covers the most common Dutch patterns but is not a full language parser.
- Reminders can be set on appointments and birthdays but do not yet send notifications.
- Tasks cannot be moved between buckets after creation.
- Data lives in the browser on one device; clearing browser data removes it, so use the JSON
  export as a backup. Attachments count towards the browser's storage quota and make the export
  larger.
