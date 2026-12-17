# Authentication, data and troubleshooting

## Authentication

LinkedIn uses cookie-based sessions. On first run:

1. The container logs in with `LINKEDIN_USERNAME` + `LINKEDIN_PASSWORD`
2. Session cookies are saved to `COOKIE_PATH` (default: `/data/cookies.json`)
3. All subsequent runs reuse the cookies — credentials are only used to refresh an expired session

If LinkedIn presents a challenge (CAPTCHA, 2FA), the extraction will fail gracefully. Re-run after completing the challenge manually in a real browser (this refreshes the session on LinkedIn's side).

## Data

All persistent data lives in the `/data` volume:

| File | Description |
|---|---|
| `linkedin.db` | SQLite database with all extracted post analytics |
| `dashboard.html` | Generated static dashboard (regenerated on each run) |
| `cookies.json` | LinkedIn session cookies |

---

## Troubleshooting

**First extraction never ran / `dashboard.html` missing**

Trigger it manually:
```bash
docker compose exec linkedin-analytics python /app/extract.py
```

**Authentication failed**

Log in to LinkedIn in a real browser from the same network, complete any challenges, then re-run extraction. The cookies file may need to be deleted first:
```bash
docker compose exec linkedin-analytics rm /data/cookies.json
docker compose exec linkedin-analytics python /app/extract.py
```

**Container exits immediately**

Check logs:
```bash
docker compose logs linkedin-analytics
```
