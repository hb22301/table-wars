# Table Wars

Table Wars is a responsive multiplication practice app for building quick, accurate recall. Start a timed run, study a table at your own pace, and compare eligible scores on shared leaderboards.

**Try it:** [https://table-wars.com/](https://table-wars.com/)

## What you can do

- **Practice tables 2–20:** Choose a custom range of tables and answer questions using factors 1–10.
- **Choose a pace:** Three difficulty levels give 7, 5, or 3 seconds per question. Each run lasts three minutes.
- **Track your results:** Runs show score, accuracy, correct and missed answers, timeouts, and best streak. Incorrect and timed-out answers can be reviewed.
- **Replay or adjust:** Start another run with the same settings, or return to setup and change your range or difficulty.
- **Study a table:** Open `/tables` for a reference of any table from 2 to 20, with factors 1–10.
- **See shared scores:** Weekly and all-time leaderboards display eligible runs. Scores require at least 70% accuracy.
- **See who is active:** The homepage shows learners currently practicing or testing, with country when available.
- **Send feedback:** Learners can send a message to the creator. The creator can review, publish, or remove feedback.
- **Use it on different screens:** The interface supports desktop and mobile layouts, with light and dark themes.

## Project structure

- `artifacts/multiplication-tables/` — React and TypeScript web app.
- `artifacts/api-server/` — Express API for leaderboards, learner presence, and feedback.
- `lib/db/` — PostgreSQL schema and Drizzle database utilities.
- `tests/` — Playwright browser and API privacy tests.

The creator tools use Clerk authentication and are restricted to the approved creator account. Leaderboard and presence data are stored in PostgreSQL.

## Development checks

This project uses pnpm workspaces. From the repository root:

```bash
pnpm install
pnpm run typecheck
pnpm --filter @workspace/multiplication-tables run test:metadata
pnpm --filter @workspace/multiplication-tables run test:analytics
```

The API privacy end-to-end suite is available with:

```bash
pnpm run test:e2e:api-privacy
```

That suite requires the API server, a reachable PostgreSQL database, and the Clerk-related environment configured for the project.
