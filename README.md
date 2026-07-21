# Pulse — Focus & Task Dashboard

A single-page productivity app combining a Pomodoro-style focus timer, a priority-tagged task list, and a lightweight stats view — built with plain HTML, CSS, and JavaScript (no framework, no build step).

**[Live Demo →](#)** *(add your GitHub Pages link here after deploying)*

## Features

- **Focus timer** — animated circular dial, 25-minute focus / 5-minute break modes
- **Task list** — add, complete, delete, and tag tasks by priority (high / medium / low)
- **Stats tracking** — sessions completed today, current day streak, and a 7-day bar chart
- **Persistent** — all data saved to `localStorage`, nothing leaves the browser
- **Responsive** — works down to mobile, respects `prefers-reduced-motion`

## Tech

Vanilla HTML/CSS/JS. No dependencies, no build tooling — open `index.html` directly or deploy as a static site.

## Run locally

```bash
git clone https://github.com/<your-username>/pulse.git
cd pulse
open index.html   # or just double-click the file
```

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select the `main` branch and `/ (root)` folder
4. Save — your site will be live at `https://<your-username>.github.io/pulse/`

## Why this project

Built to demonstrate clean vanilla JS state management (timer logic, localStorage persistence, dynamic rendering) and attention to UI/UX detail without relying on a framework or external libraries.
