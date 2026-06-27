# Beat Bento Timer

A playful Pomodoro-style timer that lets users build a “bento box” of focus blocks (e.g., 25/5, 15/3, 45/10) and run them as a sequence with sound-off visual beats and subtle animations. It includes quick presets, a simple session log with tags (study, writing, chores) stored in localStorage, and a stats view showing streaks and time spent per tag. The UI is split into clear components: Bento Builder (block editor), Timer Player (current step + controls), Session Log (history + tags), and Stats Dashboard (charts/cards).

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
