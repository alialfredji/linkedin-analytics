# LinkedIn Analytics

Pulls your own LinkedIn post analytics every day and shows them on a self-hosted dashboard.

- For people who post on LinkedIn and want their numbers over time, in one place they own.
- Runs in one Docker container: logs in with a headless browser, saves the data to SQLite and builds an HTML dashboard.
- The dashboard is served on port 8080.

## Quick start

You need Docker.

```bash
git clone https://github.com/alialfredji/linkedin-analytics
cd linkedin-analytics
cp .env.example .env
# Fill in your LinkedIn email and password, and change CRON_SCHEDULE if you want
docker compose up --build
```

Open `http://localhost:8080`.
The first run extracts data right away. After that it runs on the cron schedule (default: 6:00 UTC every day).

## Usage

Run an extraction now instead of waiting for cron:

```bash
docker compose exec linkedin-analytics python /app/extract.py
```

Stop it:

```bash
docker compose down
```

Data is kept in `./data` (database, dashboard and login cookies).

## Settings

Set these in `.env`:

| Variable | Required | Default | Description |
|---|---|---|---|
| `LINKEDIN_USERNAME` | yes | | Your LinkedIn email |
| `LINKEDIN_PASSWORD` | yes | | Your LinkedIn password |
| `DB_PATH` | | `/data/linkedin.db` | SQLite database path |
| `DASHBOARD_PATH` | | `/data/dashboard.html` | Generated dashboard path |
| `COOKIE_PATH` | | `/data/cookies.json` | Saved session cookies path |
| `CRON_SCHEDULE` | | `0 6 * * *` | Cron expression for daily run |
| `PERIOD` | | `past_28_days` | Analytics window (`past_7_days`, `past_14_days`, `past_28_days`, `past_90_days`, `past_365_days`) |

## How it works

```
LinkedIn -> Playwright (headless Chromium) -> SQLite -> HTML dashboard -> HTTP :8080
```

- `extract.py` logs in, saves the session cookies, and scrapes your post analytics into `linkedin.db`.
- `dashboard_gen.py` builds `dashboard.html` from all the data in the database.
- `serve.py` serves that one page.
- Your password is only used when the saved session has expired.

## Docs

- [Self-hosting](docs/self-hosting.md): run the prebuilt image behind Caddy, and how the image is built.
- [Authentication, data and troubleshooting](docs/troubleshooting.md): login challenges, what is stored, common fixes.
