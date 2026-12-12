# MOMENTUM — Personal OS

A standalone, mobile-first installable PWA for personal habits, tasks and reflection.

## Features
- Daily habit tracking and streaks
- Tasks with due dates and priorities
- Daily reflection
- Seven-day progress report and CSV export
- Atomic Habits coach
- Profile and light/dark themes
- Local JSON backup and restore
- Calendar `.ics` export
- Offline caching / PWA install support

## Privacy and limitations
All app data is stored locally in the browser using `localStorage`; it is not cloud-synced. Export a backup before switching browsers or devices. The notification control requests browser permission only; it does not schedule reliable background reminders. Calendar integration is an `.ics` export, not direct Google account sync.

## Deploy
This repository includes a GitHub Actions workflow to publish the repository root to GitHub Pages. In repository Settings → Pages, choose **GitHub Actions** as the build and deployment source.
