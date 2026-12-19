# Time, Energy & Productivity Tracker (100% GitHub)

A zero-cost, future-proof personal time tracker that runs on **GitHub Pages** and stores your private 30-minute logs as yearly JSON files (`data/2026.json`, `data/2027.json`, etc.) inside your own **private GitHub repository** — with automatic Git commit history on every save.

## Features
- **Daily Log (30-Min Slots):** Quick tap-buttons for Urgent, Important, Energy, and Productivity, Quick Fill Block, Copy Previous Slot, End-of-Day Reflection, and One-Click Calendar Alerts (`.ics`).
- **Weekly Planner (Full 24 Hours):** Mon–Sun 30-minute planning grid with Weekly Goals and auto-sync into Daily Log.
- **Interactive Dashboard & Eisenhower Matrix:** Multi-year filters, clickable 2x2 Matrix, Productive Hours Donut, Trends, 24-Hour Slot Heatmap, and Energy/Happiness insights.
- **Task Explorer & Backups:** Searchable Top Tasks & Daily Timeline, CSV export, JSON backup, and one-click JSON restore.
- **Cross-Device Sync (Phone + Laptop):** Conflict-safe merge-before-commit sync via the GitHub API.

## Quick Setup Summary
1. Create a **Private** repo on GitHub named `time-tracker-data` (check **Add a README file**).
2. Create a **Public** repo on GitHub named `time-tracker-app` and push this folder from VS Code.
3. On `time-tracker-app`, go to **Settings -> Pages -> Branch: main -> Save** to get your live URL.
4. Create a **Fine-Grained Personal Access Token** (`Settings -> Developer settings -> Personal access tokens -> Fine-grained tokens`) scoped **only** to `time-tracker-data` with **Contents: Read and write**.
5. Open your live GitHub Pages URL on your laptop and phone, click **GitHub Sync**, paste your Username, `time-tracker-data`, and Token once per device.
