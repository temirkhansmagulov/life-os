# Life OS

A single-page personal dashboard for running your life from one screen: tasks, habits, goals, books and courses, sleep, training, medicines and supplements, and family and friends.

**Live:** https://temirkhansmagulov.github.io/LifeOS/

## Idea

Most life dashboards fail because logging becomes a second job. Life OS is built around a **2-minute daily check-in** and a **15-minute weekly review**. The dashboard decides what matters for you: the *Today* screen ranks what needs attention right now.

## Features

- **Today**: a ranked "next moves" list (overdue tasks, habits at risk this week, missed doses, people you're overdue to contact, upcoming birthdays, goals behind pace, sleep debt) with one-tap actions, plus 8 vital indicators.
- **Tasks**: priority (P1–P3), area, due date, filters.
- **Habits**: weekly target, 14-day grid, streaks, quick-add presets.
- **Goals**: current / target metric, deadline, pace marker showing where you should be by now.
- **Learning**: books, courses and skills with progress and deadlines.
- **Health**: sleep log with a 14-day chart, training minutes per week, meds and supplements with 7-day adherence.
- **People**: how often to stay in touch with each person, last contact, birthdays.
- **Backup**: copy all data as JSON and import it back.

## Storage

- On the GitHub Pages version, data is saved in your browser's `localStorage`, on that device only. Use **Settings & data → Copy all data** to back it up or move it to another device.
- When hosted as a Claude artifact, the page uses Claude's artifact database (`claude.use("db")`) and syncs privately across devices.

## Run locally

It's one HTML file with no build step: open `index.html` in a browser.

## The routine

- **Daily (2 min):** tick habits and meds, log last night's sleep, check off tasks.
- **Sunday (15 min):** clear overdue tasks, update goal numbers, give 3 P1 tasks dates for the week, pick who to call.
