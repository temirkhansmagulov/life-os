# Life OS

A single-page personal dashboard for running your life from one place: tasks and projects, habits, money, health, books, life goals, promises and debts, family help, events, goals and a weekly review.

## How data works (v2)

Your data lives in **one JSON file on your device**, never in this repo.

1. **Open** the page. It asks you to import your database file (`lifeos-YYYY-MM-DD.json`). You can also try the sample data, start empty, or recover an unsaved session.
2. **Work** as usual. The header shows *Unsaved changes* until you export.
3. **Finish session** exports the file. Closing the tab with unsaved changes triggers the browser's "Leave site?" warning. On a computer, Ctrl/Cmd+S also exports.

A recovery copy is kept in the browser's `localStorage` (on that device only) until you export, in case a tab closes early.

> Never commit your exported `lifeos-*.json` files. This repo is public. `.gitignore` excludes them.

## Sections

- **Today**: date, habit ring, overdue/due tasks, today's habits, promises due this week, quick capture to the inbox
- **Inbox**: capture fast, turn items into tasks later
- **Tasks & projects**: area filters, active vs someday projects, tasks grouped by due date
- **Habits**: 7-day grid, streaks, weekly target
- **Money**: monthly income, expenses and net, spending by category
- **Health**: sleep, exercise and nutrition notes over 14 days
- **Books**: reading now, want to read, finished
- **Lists**: wishlist, life goals (things to do once in life), promises & debts, family help, events
- **Goals**: quarterly targets with progress
- **Weekly review**: checklist, wins, lessons, top 3 for next week
- **Data & file**: export/import, currency, areas, file format

## File format (schema v1)

One JSON object:

```json
{
  "app": "lifeos",
  "schemaVersion": 1,
  "settings": { "currency": "KZT" },
  "areas": [{ "id": "ar1", "name": "Spiritual practice" }],
  "tasks": [{ "id": "t1", "title": "…", "areaId": "ar1", "projectId": "", "due": "2026-12-01", "priority": "normal", "done": false }],
  "habits": [{ "id": "h1", "name": "…", "areaId": "ar1", "target": 7, "log": { "2026-11-27": 1 } }],
  "transactions": [{ "id": "x1", "date": "2026-11-27", "type": "expense", "amount": 3500, "category": "Transport" }]
}
```

Other lists: `inbox`, `projects`, `metrics`, `books`, `wishlist`, `bucket`, `promises`, `family`, `events`, `goals`, `reviews`. Every record has an `id`; missing lists are created empty on import; unknown fields are kept.

## Accounts / database later

All reading and writing goes through the `Store` adapter in `index.html`. To add accounts or a backend, replace `Store` with API calls; the views don't change.

## Run locally

One HTML file, no build step: open `index.html` in a browser.
